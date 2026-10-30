```shell

#!/usr/bin/env python3
"""HiCache L3 复用通用验证脚本（A5 / DP-attention / C128）。

只做验证：不启动服务、不依赖 sglang 包（纯标准库），可直接在 A5 宿主机上跑。

三项内容
  1. 自命中   cold -> L1(device+host) -> /flush_cache -> L3(storage)
              硬判据：cold=0、L1 命中且 block 对齐、L3 命中长度 == L1
              软判据：L1 与 L3 的数值差落在"本机噪声底"内（见下）
  2. 跨机复用 A 服务写入 L3 -> 两边 flush -> B 服务（可跨机）读取（--b）
  3. rank 试探 dp-attention 下换一个 dp rank 读同一前缀（--probe-ranks）

为什么数值判据要自适应
  A5 上同一请求连打两次（纯 L1 命中、或纯 L3 命中）本身就会有 ~1.0 的
  mean|Δlogprob| 抖动，这是平台的批/切片不确定性，与缓存无关。所以脚本
  在跑内先测噪声底 floor = max(Δ(L1a,L1b), Δ(L3a,L3b))，再用
  max(--noise, 3*floor) 当阈值：坏数据（实测 9~10）依然判 FAIL，
  正常抖动不会误报。

用法
  单服务自命中：
      python3 l3_cross_check.py --a http://<host>:<port>

  两服务共享一个 mooncake master（跨机复用）：
      python3 l3_cross_check.py --a http://<hostA>:<port> --b http://<hostB>:<port>

  多长度 + 额外 dp rank 试探：
      python3 l3_cross_check.py --a ... --b ... --tokens 3000 4096 8000 --probe-ranks 1

注意
  * 前缀长度 <= --block-tokens（C128 默认 2048）时不会被缓存，cached=0 是正常行为。
  * 默认每次用随机前缀，保证 "cold" 真的是冷的；要复现同一组前缀请传 --seed，
    但第二次用同一个 seed 跑时 cold 会命中上次留下的 L3。
  * 退出码 0 = 全部硬/软判据通过。
"""
import argparse
import json
import random
import statistics
import sys
import time
import urllib.error
import urllib.request

TIMEOUT = 1800


# --------------------------------------------------------------------------- IO
def _post(url, body, timeout=TIMEOUT):
    req = urllib.request.Request(
        url, data=json.dumps(body).encode(), headers={"Content-Type": "application/json"}
    )
    return json.load(urllib.request.urlopen(req, timeout=timeout))


def gen(base, ids, max_new_tokens, dp_rank):
    """打一次 /generate；返回 cached / output_ids / 逐 token logprob / 耗时。"""
    body = {
        "input_ids": list(ids),
        "sampling_params": {
            "max_new_tokens": max_new_tokens,
            "temperature": 0,
            "ignore_eos": True,
        },
        "return_logprob": True,
        "logprob_start_len": -1,
    }
    if dp_rank is not None:
        body["routed_dp_rank"] = int(dp_rank)
    tic = time.perf_counter()
    js = _post(base.rstrip("/") + "/generate", body)
    wall = (time.perf_counter() - tic) * 1000.0
    meta = js.get("meta_info", {}) or {}
    return {
        "cached": int(meta.get("cached_tokens", 0) or 0),
        "out": js.get("output_ids") or [],
        "lp": [float(t[0]) for t in (meta.get("output_token_logprobs") or [])],
        "wall": wall,
    }


def flush(base, timeout_s=120):
    """清 device+host，只留 L3。服务忙时会返回非 200，重试几次。"""
    url = base.rstrip("/") + "/flush_cache"
    for _ in range(5):
        for body in ({"timeout": 60}, None):
            try:
                if body is None:
                    req = urllib.request.Request(
                        url + "?timeout=60", data=b"", method="POST"
                    )
                    urllib.request.urlopen(req, timeout=timeout_s).read()
                else:
                    _post(url, body, timeout=timeout_s)
                return True
            except Exception:
                continue
        time.sleep(3)
    return False


def server_info(base):
    try:
        return json.load(
            urllib.request.urlopen(base.rstrip("/") + "/server_info", timeout=60)
        )
    except Exception:
        return {}


# ----------------------------------------------------------------- comparisons
def diff(a, b):
    """两次命中的差异：logprob 平均/最大偏差 + 首个不同的输出 token 位置。"""
    n = min(len(a["lp"]), len(b["lp"]))
    out = {"n": n, "mean": 0.0, "max": 0.0, "first": -1}
    if n:
        d = [abs(a["lp"][i] - b["lp"][i]) for i in range(n)]
        out["mean"], out["max"] = statistics.fmean(d), max(d)
    m = min(len(a["out"]), len(b["out"]))
    if m:
        out["first"] = next((i for i in range(m) if a["out"][i] != b["out"][i]), -1)
    return out


def fmt(d):
    if d["n"] == 0:
        return "无 logprob"
    tail = "token 全同" if d["first"] < 0 else f"first_diff={d['first']}"
    return f"mean|dlp|={d['mean']:.4f} max={d['max']:.4f} {tail}"


def align(tokens, block_tokens):
    """C128 下可缓存的前缀长度：完整 block 的整数倍（严格小于 tokens）。"""
    if block_tokens <= 0:
        return tokens
    return (max(tokens - 1, 0) // block_tokens) * block_tokens


# ---------------------------------------------------------------------- report
class Report:
    def __init__(self):
        self.checks = []
        self.rows = []

    def check(self, name, ok, detail=""):
        self.checks.append((name, bool(ok)))
        print(f"  [{'PASS' if ok else 'FAIL'}] {name:<30} {detail}", flush=True)

    def info(self, name, detail=""):
        print(f"  [info] {name:<30} {detail}", flush=True)

    def row(self, mode, length, expect, cold, l1, l3):
        self.rows.append((mode, length, expect, cold, l1, l3))

    def summary(self):
        if self.rows:
            print("\n汇总（cached_tokens）")
            print(f"  {'相位':<8}{'长度':>7}{'期望':>7}{'cold':>7}{'L1':>7}{'L3':>7}")
            for mode, length, expect, cold, l1, l3 in self.rows:
                print(
                    f"  {mode:<8}{length:>7}{expect:>7}"
                    f"{str(cold):>7}{str(l1):>7}{str(l3):>7}"
                )
        bad = [n for n, ok in self.checks if not ok]
        print("\n" + "=" * 78)
        if not self.checks:
            print("没有执行任何判定")
            return 1
        if bad:
            print(f"RESULT FAIL  失败项({len(bad)}): {', '.join(bad)}")
            return 1
        print(f"RESULT PASS  {len(self.checks)} 项判定全部通过")
        return 0


# ---------------------------------------------------------------------- suites
def suite_self(base, length, args, rep):
    expect = align(length, args.block_tokens)
    ids = rep.ids_for(length, "self")
    rep.info(
        f"自命中 {length}",
        f"page={rep.page_size} block={args.block_tokens} 期望={expect}",
    )

    if expect <= 0:
        d = gen(base, ids, args.gen, args.dp_rank)
        rep.check("短于一个 block 不缓存", d["cached"] == 0, f"cached={d['cached']}（预期 0）")
        rep.row("self", length, 0, d["cached"], "-", "-")
        return

    cold = gen(base, ids, args.gen, args.dp_rank)
    l1a = gen(base, ids, args.gen, args.dp_rank)
    l1b = gen(base, ids, args.gen, args.dp_rank)
    rep.check("cold 未命中", cold["cached"] == 0, f"cached={cold['cached']}")
    rep.check("L1 命中", l1a["cached"] > 0, f"cached={l1a['cached']} wall={l1a['wall']:.0f}ms")
    if args.block_tokens > 0:
        rep.check(
            "L1 长度 block 对齐",
            l1a["cached"] == expect,
            f"cached={l1a['cached']} 期望={expect}",
        )

    if not flush(base):
        rep.check("flush", False, "/flush_cache 一直失败")
        return
    time.sleep(args.settle)
    l3a = gen(base, ids, args.gen, args.dp_rank)
    if not flush(base):
        rep.check("flush", False, "/flush_cache 一直失败")
        return
    time.sleep(args.settle)
    l3b = gen(base, ids, args.gen, args.dp_rank)

    rep.check("L3 命中", l3a["cached"] > 0, f"cached={l3a['cached']} wall={l3a['wall']:.0f}ms")
    rep.check(
        "L3 与 L1 长度一致",
        l3a["cached"] == l1a["cached"],
        f"L3={l3a['cached']} L1={l1a['cached']}",
    )

    floor = max(diff(l1a, l1b)["mean"], diff(l3a, l3b)["mean"])
    thr = min(args.max_threshold, max(args.noise, args.floor_factor * floor))
    d_l1_l3 = diff(l1a, l3a)
    rep.info(
        "本机噪声底",
        f"floor={floor:.4f} 阈值={thr:.4f}"
        f"（min({args.max_threshold}, max({args.noise}, {args.floor_factor}×floor))）",
    )
    rep.check("L3 与 L1 数值一致", d_l1_l3["mean"] <= thr, fmt(d_l1_l3))
    rep.info("cold vs L3（参考）", fmt(diff(cold, l3a)))
    rep.row("self", length, expect, cold["cached"], l1a["cached"], l3a["cached"])


def suite_cross(a, b, length, args, rep):
    expect = align(length, args.block_tokens)
    rep.info(f"跨服务 {length}", f"期望={expect}")
    if expect <= 0:
        rep.info("跨服务", f"跳过：{length} <= block {args.block_tokens}，不会被缓存")
        return

    ctrl_ids = rep.ids_for(length, "ctrl")
    ids = rep.ids_for(length, "cross")

    if not flush(b):
        rep.check("B flush", False, "/flush_cache 一直失败")
        return
    time.sleep(args.settle)
    b_ctrl = gen(b, ctrl_ids, args.gen, args.dp_rank)
    rep.check("B 控制组未命中", b_ctrl["cached"] == 0, f"cached={b_ctrl['cached']}（换新前缀）")

    flush(a)
    flush(b)
    time.sleep(args.settle)
    a_w = gen(a, ids, args.gen, args.dp_rank)
    rep.check("A 首次写入", a_w["cached"] == 0, f"cached={a_w['cached']}")
    time.sleep(args.settle)

    flush(a)
    flush(b)
    time.sleep(args.settle)
    b_r = gen(b, ids, args.gen, args.dp_rank)
    rep.check(
        "B 从 L3 读到 A 的数据",
        b_r["cached"] > 0,
        f"cached={b_r['cached']} wall={b_r['wall']:.0f}ms",
    )
    if args.block_tokens > 0:
        rep.check(
            "B 命中长度 block 对齐",
            b_r["cached"] == expect,
            f"cached={b_r['cached']} 期望={expect}",
        )

    a_r = gen(a, ids, args.gen, args.dp_rank)
    rep.check("A 自读（自检）", a_r["cached"] > 0, f"cached={a_r['cached']}")
    rep.info("A vs B 输出（参考）", fmt(diff(b_r, a_r)) + "  同请求重复本身也有抖动")
    rep.row("cross", length, expect, b_ctrl["cached"], a_w["cached"], b_r["cached"])

    for rank in args.probe_ranks:
        flush(b)
        time.sleep(args.settle)
        other = gen(b, ids, args.gen, rank)
        rep.info(
            f"B dp_rank={rank} 读",
            f"cached={other['cached']}（>0 说明 L3 对象不按 dp rank 隔离）",
        )


# ------------------------------------------------------------------------ main
def main():
    ap = argparse.ArgumentParser(
        description="HiCache L3 复用验证：自命中 / 跨机复用 / rank 试探（不启动服务）",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog=__doc__,
    )
    ap.add_argument("--a", required=True, help="服务 A 地址，如 http://192.168.25.216:31000")
    ap.add_argument("--b", help="服务 B 地址；给了才做跨服务复用测试")
    ap.add_argument(
        "--tokens",
        type=int,
        nargs="+",
        default=[3000, 4096],
        help="前缀 token 数，可多个（默认 3000 4096）",
    )
    ap.add_argument("--gen", type=int, default=16, help="每次生成 token 数（默认 16）")
    ap.add_argument("--page-size", type=int, default=0, help="页大小；0 = 从 /server_info 取")
    ap.add_argument(
        "--block-tokens",
        type=int,
        default=2048,
        help="压缩块 token 数（DSV4 C128 = 2048）；0 = 关闭 block 判定",
    )
    ap.add_argument("--dp-rank", type=int, default=0, help="routed_dp_rank（默认 0）")
    ap.add_argument(
        "--probe-ranks",
        type=int,
        nargs="*",
        default=[],
        help="跨服务时额外尝试的 dp rank，如 --probe-ranks 1 2",
    )
    ap.add_argument(
        "--noise",
        type=float,
        default=0.35,
        help="L1 vs L3 的 mean|Δlogprob| 基础阈值（默认 0.35）",
    )
    ap.add_argument(
        "--floor-factor",
        type=float,
        default=3.0,
        help="阈值再取 max(noise, floor_factor × 本机噪声底)（默认 3.0）",
    )
    ap.add_argument(
        "--max-threshold",
        type=float,
        default=5.0,
        help="数值判据阈值封顶（默认 5.0）：实测坏数据在 9~10，封顶避免噪声底过大时漏判",
    )
    ap.add_argument("--settle", type=float, default=12.0, help="flush/写入后等待秒数（默认 12）")
    ap.add_argument(
        "--seed",
        type=int,
        default=None,
        help="前缀随机种子；不给则每次随机（保证 cold 真的是冷的）",
    )
    args = ap.parse_args()

    rep = Report()
    info = server_info(args.a)
    rep.page_size = args.page_size or int(info.get("page_size", 128) or 128)
    rep.info(
        "服务 A",
        f"{args.a} page_size={rep.page_size} "
        f"hicache={info.get('enable_hierarchical_cache', '?')}",
    )
    if args.b:
        bi = server_info(args.b)
        rep.info("服务 B", f"{args.b} page_size={bi.get('page_size', '?')}")

    seed = args.seed if args.seed is not None else random.randrange(10**9)
    print(
        f"[seed] {seed}  （要复现请传 --seed {seed}；复跑会让 cold 命中上次的 L3）",
        flush=True,
    )

    def ids_for(length, purpose):
        r = random.Random(f"{seed}:{purpose}:{length}")
        return [r.randrange(1000, 100000) for _ in range(length)]

    rep.ids_for = ids_for

    if args.block_tokens > 0 and any(t <= args.block_tokens for t in args.tokens):
        rep.info(
            "提示",
            f"有 <= {args.block_tokens} 的前缀：低于一个 block 不会被缓存，cached=0 属正常",
        )

    print("\n== 1) 服务 A 自命中 ==", flush=True)
    for length in args.tokens:
        suite_self(args.a, length, args, rep)

    if args.b:
        print("\n== 2) 跨服务复用（A 写 -> B 读） ==", flush=True)
        for length in args.tokens:
            suite_cross(args.a, args.b, length, args, rep)

    return rep.summary()


if __name__ == "__main__":
    sys.exit(main())


```