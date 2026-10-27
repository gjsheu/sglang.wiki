```shell

#!/usr/bin/env bash
# =============================================================================
# verify_qwen_mooncake.sh — 验证 Qwen/GLM/DSV4 + mooncake L3 服务
#   1) 健康检查（/ready，不触发推理）
#   2) 基础推理（OpenAI 兼容端点）
#   3) 前缀缓存命中（重复请求 cached_tokens > 0）
#   4) L3 一致性：flush 清掉 L1/L2 后再打同一 prompt，输出必须与 L1 命中
#      逐 token 完全一致，且 cached_tokens 不能变少；
#      同时报告 cold 与 L1 命中是否一致（数值参考项，不一致只算警告）
#
# 用法：
#   bash verify_qwen_mooncake.sh
#   PORT=8001 DP_SIZE=4 bash verify_qwen_mooncake.sh   # 开了 dp attention 时
#   SKIP_DEEP=1 bash verify_qwen_mooncake.sh           # 只做 1~3
# 环境变量：PORT(8001) LOG_DIR NEW_TOKENS(16) REPEATS(90) SKIP_DEEP(0)
#           DP_SIZE(1) SETTLE_COLD(8) SETTLE_FLUSH(15) L3_RETRIES(3)
#
#   DP_SIZE：attention 的数据并行组数（--dp-size / --attn-dp-size 的值）。
#   dp attention 下每个 rank 有自己的一份 radix 树，连续请求可能落到不同 rank，
#   所以"第二次请求"不一定命中。本脚本会连打到出现第一次命中为止，并用那次作
#   L1 基准；dp=1 时行为与以前一致（第 2 次就该命中）。
#
# 第 4 项要求 server 带：
#   --hicache-storage-prefetch-policy wait_complete   # 冷读等 L3 prefetch 完成
#   （--enable-cache-report 只影响 OpenAI 端点的 usage；/generate 一直返回
#    meta_info.cached_tokens，所以第 4 项不需要它）
# =============================================================================
set -eo pipefail

DIR=$(cd "$(dirname "$0")" && pwd)
PORT=${PORT:-8001}
LOG_DIR=${LOG_DIR:-$DIR/logs}
SKIP_DEEP=${SKIP_DEEP:-0}
NEW_TOKENS=${NEW_TOKENS:-16}
REPEATS=${REPEATS:-90}             # 第 4 项 prompt 重复次数，约 REPEATS*11 token
DP_SIZE=${DP_SIZE:-1}              # attention dp 组数，决定预热次数
SETTLE_COLD=${SETTLE_COLD:-8}      # cold 之后等 L2→L3 落盘
SETTLE_FLUSH=${SETTLE_FLUSH:-15}   # flush 之后等 L2→L3 落盘（put 是异步的）
L3_RETRIES=${L3_RETRIES:-3}        # L3 没命中时再等再试的次数

PASS=0; FAIL=0; WARN=0
ok()   { echo "  [PASS] $*"; PASS=$((PASS+1)); }
bad()  { echo "  [FAIL] $*"; FAIL=$((FAIL+1)); }
warn() { echo "  [WARN] $*"; WARN=$((WARN+1)); }

API="http://127.0.0.1:${PORT}"
MODEL_NAME="$(curl -s -m 3 "$API/v1/models" 2>/dev/null | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["data"][0]["id"])' 2>/dev/null || echo "")"

# /ready 只查状态不推理；老版本没有 /ready 时退回 /health（会生成 1 个 token）
wait_ready() {
  local n=$1 i code
  for i in $(seq 1 "$n"); do
    code=$(curl -s -o /dev/null -w "%{http_code}" -m 3 "$API/ready" || true)
    if [ "$code" = "200" ]; then return 0; fi
    if [ "$code" = "404" ]; then
      code=$(curl -s -o /dev/null -w "%{http_code}" -m 15 "$API/health" || true)
      if [ "$code" = "200" ]; then return 0; fi
    fi
    sleep 2
  done
  return 1
}

echo "=============================================="
echo " L3 验证 (server :$PORT, prompt≈$((REPEATS*11)) token, dp=$DP_SIZE)"
echo "=============================================="

# ---------- 1. 健康检查 ----------
echo ""
echo "== 1. 健康检查 =="
if wait_ready 20; then ok "$API/ready = 200"; else bad "服务未就绪（/ready 超时）"; fi

BACKEND="$(curl -s -m 5 "$API/hicache/storage-backend" 2>/dev/null || true)"
case "$BACKEND" in
  *hicache_storage_backend*)
    echo "  [INFO] backend: $(echo "$BACKEND" | python3 -c 'import sys,json
d=json.load(sys.stdin)
print(" ".join(f"{k}={v}" for k,v in d.items()))' 2>/dev/null || echo "$BACKEND")" ;;
  *) echo "  [INFO] /hicache/storage-backend 未开放（需要 --admin-api-key），跳过" ;;
esac

# ---------- 2. 基础推理 ----------
echo ""
echo "== 2. 基础推理 =="
RESP=$(curl -s -m 120 "$API/v1/chat/completions" -H "Content-Type: application/json" \
  -d "{\"model\":\"${MODEL_NAME:-default}\",\"messages\":[{\"role\":\"user\",\"content\":\"Say hello in one short sentence.\"}],\"max_tokens\":24,\"temperature\":0}" 2>/dev/null || true)
CONTENT=$(echo "$RESP" | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["choices"][0]["message"]["content"][:60].replace("\n"," "))' 2>/dev/null || true)
if [ -n "$CONTENT" ]; then ok "推理返回: $CONTENT"; else bad "推理失败（见 $LOG_DIR/server.log）"; fi

# ---------- 3. 前缀缓存命中 ----------
echo ""
echo "== 3. 重复请求（前缀缓存命中） =="
P3="$(python3 -c 'print("Please explain the theory of relativity in simple terms. " * 40)')"
CACHED3="$(API="$API" P3="$P3" NEW="$NEW_TOKENS" DP="$DP_SIZE" python3 - <<'PY'
import json, os, urllib.request
api, p, dp = os.environ["API"], os.environ["P3"], max(1, int(os.environ["DP"]))
attempts = max(2, dp * 2)


def gen():
    body = json.dumps({"text": p, "sampling_params": {
        "max_new_tokens": 8, "temperature": 0, "top_k": 1, "ignore_eos": True}}).encode()
    req = urllib.request.Request(api + "/generate", data=body,
                                headers={"Content-Type": "application/json"})
    d = json.load(urllib.request.urlopen(req, timeout=300))
    mi = d.get("meta_info") or {}
    return int(mi.get("prompt_tokens") or 0), int(mi.get("cached_tokens") or 0)


pt = 0
seq = []
for _ in range(attempts):
    pt, c = gen()
    seq.append(c)
    if c > 0:                      # dp>1 时命中按 rank 私有，出现即算生效
        break
print(f"{max(seq)} {pt} {seq[0]} {' '.join(str(x) for x in seq)}")
PY
)"
read -r C2 PT C1 SEQ <<< "$CACHED3"
C2=${C2:-0}; PT=${PT:-0}; C1=${C1:-0}; SEQ=${SEQ:-0}
if [ "${C2:-0}" -gt 0 ] 2>/dev/null; then
  ok "重复请求命中: cached-token=$C2/${PT}（各次: ${SEQ}；首次 ${C1}）"
else
  echo "  [INFO] 重复请求 cached-token=$C2/${PT}（各次: ${SEQ}；没开 radix/hicache 时属正常）"
fi

# ---------- 4. L3 一致性（L1 命中 vs L3 命中逐 token 对比） ----------
# 流程：唯一 prompt 打一次（写 L2/L3）→ 预热到出现 L1 命中（基准）
#       → /flush_cache 清 L1/L2（L3 保留）→ 再打（命中只能来自 L3）
# 判定：L3 命中的 output_ids 必须和 L1 命中逐 token 相同，cached_tokens 不能变少。
# 注意：L2→L3 写入是异步的，flush 之后必须等够（SETTLE_FLUSH）并重试（L3_RETRIES），
# 否则会把"还没落盘"误判成"L3 数据缺失"。
echo ""
echo "== 4. L3 一致性（L3 命中 vs L1 命中） =="
if [ "$SKIP_DEEP" = "1" ]; then
  echo "  [INFO] SKIP_DEEP=1，跳过第 4 项"
else
  DEEP_OUT=$(API="$API" NEW="$NEW_TOKENS" REPEATS="$REPEATS" DP="$DP_SIZE" \
             SETTLE_COLD="$SETTLE_COLD" SETTLE_FLUSH="$SETTLE_FLUSH" \
             L3_RETRIES="$L3_RETRIES" python3 - <<'PY'
import json, os, sys, time, urllib.error, urllib.request, uuid

API = os.environ["API"]
NEW = int(os.environ.get("NEW", "16"))
DP = max(1, int(os.environ.get("DP", "1")))
TOPK = 3


def post(path, payload, timeout=1800):
    raw = isinstance(payload, (bytes, type(None)))
    req = urllib.request.Request(
        API + path, data=payload if raw else json.dumps(payload).encode(),
        headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req, timeout=timeout) as r:
        return r.status, r.read()


def _num(x):
    """logprob 可能是 None（有的后端不给），降级成 None，不要抛异常。"""
    try:
        return float(x)
    except (TypeError, ValueError):
        return None


def _top(pos, k):
    out = []
    for item in pos or []:
        if not item:
            continue
        lp = _num(item[0])
        if lp is None:
            continue
        out.append((lp, int(item[1]), item[2] if len(item) > 2 else None))
        if len(out) >= k:
            break
    return out


def gen(prompt):
    payload = {"text": prompt,
               "sampling_params": {"max_new_tokens": NEW, "temperature": 0,
                                   "top_k": 1, "ignore_eos": True},
               "return_logprob": True, "top_logprobs_num": TOPK,
               "return_text_in_logprobs": True}
    try:
        _, raw = post("/generate", payload)
    except urllib.error.HTTPError:
        payload.pop("return_text_in_logprobs", None)
        payload.pop("top_logprobs_num", None)
        payload.pop("return_logprob", None)
        _, raw = post("/generate", payload)
    d = json.loads(raw)
    mi = d.get("meta_info") or {}
    ids = list(d.get("output_ids") or d.get("output_token_ids") or [])
    lp = mi.get("output_token_logprobs") or []
    top = mi.get("output_top_logprobs") or []
    return {"ids": ids, "text": d.get("text") or "",
            "cached": int(mi.get("cached_tokens") or 0),
            "pt": int(mi.get("prompt_tokens") or 0),
            "lp0": _num(lp[0][0]) if lp and lp[0] else None,
            "top": [_top(pos, TOPK) for pos in top]}


def flush(tries=3):
    for i in range(tries):
        try:
            st, body = post("/flush_cache?timeout=120", b"", timeout=200)
            if st == 200:
                return True
            print(f"CHECK info flush 被拒({st}): "
                  f"{body.decode('utf-8', 'replace').strip()[:160]}")
        except urllib.error.HTTPError as e:
            print("CHECK info flush 失败"
                  f"({e.code}): {e.read().decode('utf-8', 'replace').strip()[:160]}"
                  "（通常是有请求在跑）")
        except Exception as e:  # noqa: BLE001
            print(f"CHECK info flush 异常: {e}")
        time.sleep(3 + 5 * i)
    return False


def tops(run, idx):
    if idx >= len(run["top"]) or not run["top"][idx]:
        return "no-logprob"
    out = []
    for lp, tid, txt in run["top"][idx]:
        name = (txt if txt is not None else str(tid)).replace("\n", "\\n")[:12]
        out.append(f"{name}={lp:+.2f}")
    return " ".join(out)


try:
    prompt = ("L3 consistency check %s. " % uuid.uuid4().hex[:12]) + \
             ("Please explain the theory of relativity in simple terms. "
              * int(os.environ.get("REPEATS", "90")))

    r_cold = gen(prompt)
    print(f"CHECK info cold cached={r_cold['cached']}/{r_cold['pt']}"
          + ("" if r_cold["cached"] == 0 else "（不干净，L3 里已有同 prompt，建议先清 backend）"))
    if r_cold["pt"] <= 0 or not r_cold["ids"]:
        print("CHECK deep ERROR cold 请求失败（见 server.log）")
        sys.exit(0)
    time.sleep(float(os.environ.get("SETTLE_COLD", "8")))   # 等 L2→L3 落盘

    # dp attention 下 L1 命中是 rank 私有的：连打到出现命中为止，用那次当基准。
    warm_attempts = max(2, DP * 2 + 1)
    cached_seq = []
    r_l1 = None
    for _ in range(warm_attempts):
        r = gen(prompt)
        cached_seq.append(r["cached"])
        if r["cached"] > 0:
            r_l1 = r
            break
    if r_l1 is None:
        print(f"CHECK l1hit FAIL 连打 {len(cached_seq)} 次 cached 全是 0"
              f"（序列 {cached_seq}），L1 没命中，无法对照")
        if DP > 1:
            print("    提示：dp attention 下每个 rank 一份缓存，可调大 DP_SIZE，"
                  "或关掉 --enable-dp-attention 再测")
        sys.exit(0)
    if len(cached_seq) > 1:
        print(f"CHECK info L1 基准取自第 {len(cached_seq)} 次请求"
              f"（各次 cached={cached_seq}）")

    if not flush():
        print("CHECK deep ERROR /flush_cache 失败，无法隔离 L3")
        sys.exit(0)
    settle = float(os.environ.get("SETTLE_FLUSH", "15"))
    retries = max(1, int(os.environ.get("L3_RETRIES", "3")))
    time.sleep(settle)
    r_l3 = gen(prompt)
    tried = 1
    while r_l3["cached"] <= 0 and tried < retries:
        time.sleep(settle)
        r_l3 = gen(prompt)
        tried += 1
    if tried > 1:
        print(f"CHECK info L3 第 {tried} 次尝试才命中（间隔 {settle:.0f}s）")
    r_again = gen(prompt)

    print(f"CHECK info L1 cached={r_l1['cached']}/{r_l1['pt']} lp0={r_l1['lp0']}")
    print(f"CHECK info L3 cached={r_l3['cached']}/{r_l3['pt']} lp0={r_l3['lp0']}")

    if not r_l3["ids"]:
        print("CHECK content FAIL L3 命中后请求失败（cached="
              f"{r_l3['cached']}，见 server.log）")
        sys.exit(0)

    if r_cold["ids"] == r_l1["ids"]:
        print(f"CHECK cold PASS cold 与 L1 命中逐 token 全等（{len(r_cold['ids'])} tokens，"
              f"数值可复现）")
    else:
        n = min(len(r_cold["ids"]), len(r_l1["ids"]))
        i = next((k for k in range(n) if r_cold["ids"][k] != r_l1["ids"][k]), n)
        ca = r_cold["ids"][i] if i < len(r_cold["ids"]) else "EOF"
        la = r_l1["ids"][i] if i < len(r_l1["ids"]) else "EOF"
        gap = ""
        if i < len(r_l1["top"]) and r_l1["top"][i] and i < len(r_cold["ids"]):
            cand = {tid: lp for lp, tid, _ in r_l1["top"][i]}
            if ca in cand:
                rank = [t for _, t, _ in r_l1["top"][i]].index(ca) + 1
                d = abs(r_l1["top"][i][0][0] - cand[ca])
                gap = f"，cold 首选在 L1 的 top 里 rank={rank}、logprob 差 {d:.3f}"
                gap += "（近打平，属数值抖动）" if d < 0.5 else "（差距大）"
        print(f"CHECK cold INFO cold 与 L1 命中不同：首个差异 token#{i}"
              f"（cold={ca} L1={la}{gap}）")
        if r_cold["lp0"] is not None and r_l1["lp0"] is not None:
            print(f"    lp0 cold={r_cold['lp0']:+.3f} L1={r_l1['lp0']:+.3f}"
                  f"（差 {abs(r_cold['lp0'] - r_l1['lp0']):.3f}）")

    if r_l3["cached"] >= r_l1["cached"]:
        print(f"CHECK coverage PASS L3 读回覆盖 {r_l3['cached']} >= L1 {r_l1['cached']}"
              f"（prompt {r_l3['pt']}）")
    else:
        print(f"CHECK coverage FAIL L3 读回覆盖 {r_l3['cached']} < L1 {r_l1['cached']}"
              f"（prompt {r_l3['pt']}：先排除落盘延迟（加大 SETTLE_FLUSH/L3_RETRIES），"
              f"再查 prefetch_policy=wait_complete 与传输层）")

    if r_l3["cached"] <= 0:
        print("CHECK content FAIL L3 完全没命中（cached=0），本次比较无意义："
              "先确认 L3 真的写进去了（master 的 Keys / get_all_segments），"
              "或加大 SETTLE_FLUSH")
    elif r_l3["ids"] == r_l1["ids"]:
        print(f"CHECK content PASS L3 与 L1 逐 token 全等（{len(r_l1['ids'])} tokens，"
              f"cached {r_l1['cached']}/{r_l3['cached']}）")
    else:
        n = min(len(r_l1["ids"]), len(r_l3["ids"]))
        i = next((k for k in range(n) if r_l1["ids"][k] != r_l3["ids"][k]), n)
        a = r_l1["ids"][i] if i < len(r_l1["ids"]) else "EOF"
        b = r_l3["ids"][i] if i < len(r_l3["ids"]) else "EOF"
        print(f"CHECK content FAIL L3 与 L1 不一致：首个差异 token#{i}"
              f"（L1={a} L3={b}，长度 {len(r_l1['ids'])}/{len(r_l3['ids'])}）")
        print(f"    token#{i}  L1 top: {tops(r_l1, i)}")
        print(f"    token#{i}  L3 top: {tops(r_l3, i)}")
        print(f"    L1 text: {r_l1['text'][:80]!r}")
        print(f"    L3 text: {r_l3['text'][:80]!r}")

    print("CHECK info HIT3 与 L3 " + ("一致（读回后稳定）" if r_again["ids"] == r_l3["ids"]
                                      else "不一致（L3 读回不稳定，可重跑确认）"))
except Exception as e:  # noqa: BLE001
    print(f"CHECK deep ERROR {type(e).__name__}: {e}")
PY
)
  echo "$DEEP_OUT" | sed 's/^/  /'
  while IFS= read -r line; do
    case "$line" in
      "CHECK coverage PASS"*) ok "L3 读回的 token 数与 L1 命中一致（数据完整）" ;;
      "CHECK coverage FAIL"*) bad "L3 读回的 token 数比 L1 少（L3 数据缺失/传输失败）" ;;
      "CHECK content PASS"*)  ok "L3 命中输出与 L1 命中逐 token 一致" ;;
      "CHECK content FAIL"*)  bad "L3 命中输出与 L1 命中不一致（L3 数据损坏或未命中）" ;;
      "CHECK cold PASS"*)     ok "cold 与 L1 命中逐 token 一致（数值可复现）" ;;
      "CHECK cold INFO"*)     warn "cold 与 L1 命中不同（prefill 形状不同导致的数值差异，非缺陷；详见上面 top-k）" ;;
      "CHECK l1hit FAIL"*)    bad "L1 未命中，无法做 L3 对照" ;;
      "CHECK deep ERROR"*)    bad "L3 一致性测试执行失败" ;;
    esac
  done <<< "$DEEP_OUT"
fi

# ---------- 汇总 ----------
echo ""
echo "=============================================="
if [ "$FAIL" = "0" ]; then
  if [ "$WARN" = "0" ]; then
    echo " 结果: $PASS 项通过, 0 项失败 ✅"
  else
    echo " 结果: $PASS 项通过, $WARN 项警告, 0 项失败 ✅"
  fi
  exit 0
else
  echo " 结果: $PASS 项通过, $WARN 项警告, $FAIL 项失败 ❌（详见 $LOG_DIR/）"
  exit 1
fi


```