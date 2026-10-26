```shell

#!/bin/bash
# 三段测量：cold / L1 命中 / flush 后（缓存被清空，命中只能来自 L3）
#   bash ttft_a5_v2.sh mooncake
#   LABEL=memcache URL=http://127.0.0.1:9827 SIZES="8192 16384" ROUNDS=3 bash ttft_a5_v2.sh
set -uo pipefail

LABEL=${1:-${LABEL:-test}}
URL=${URL:-http://127.0.0.1:30000}
MODEL=${MODEL:-/mnt/share/w00936111/GLM-5.2-W8A8C8-mxfp8}
SIZES=${SIZES:-"8192"}
ROUNDS=${ROUNDS:-3}
SETTLE=${SETTLE:-20}

gen_bodies() {
    MODEL="$MODEL" SIZES="$SIZES" python3 - <<'PY'
import json, os, sys
model = os.environ["MODEL"]
sizes = [int(x) for x in os.environ["SIZES"].split()]
seed = ("In a distant observatory the astronomer catalogued every variable star "
        "while the quantum computer simulated turbulence in a cryogenic chamber. ")
tok = None
try:
    from transformers import AutoTokenizer
    tok = AutoTokenizer.from_pretrained(model, trust_remote_code=True, local_files_only=True)
except Exception as e:
    print(f"# tokenizer 不可用({type(e).__name__})，改用服务端分词，token 数不精确",
          file=sys.stderr)
for n in sizes:
    prompt = seed * max(1, (n + 19) // 20)
    body = {"sampling_params": {"max_new_tokens": 1, "temperature": 0},
            "stream": True, "stream_options": {"include_usage": True}}
    real = "-"
    if tok is not None:
        ids = tok.encode(prompt)
        body["input_ids"] = ids
        real = str(len(ids))
    else:
        body["text"] = prompt
    path = f"/tmp/ttft_body_{n}.json"
    json.dump(body, open(path, "w"))
    print(f"{n}\t{path}\t{real}")
PY
}

read_stat() {
    python3 - "$1" <<'PY'
import json, re, sys
txt = open(sys.argv[1], encoding="utf-8", errors="replace").read()
cached = prompt = None
try:
    first = txt.lstrip().splitlines()[0]
    mi = (json.loads(first) or {}).get("meta_info") or {}
    cached, prompt = mi.get("cached_tokens"), mi.get("prompt_tokens")
except Exception:
    pass
if cached is None:
    m = re.findall(r'"cached_tokens":\s*(\d+)', txt)
    cached = int(m[-1]) if m else 0
if prompt is None:
    m = re.findall(r'"prompt_tokens":\s*(\d+)', txt)
    prompt = int(m[-1]) if m else 0
print(int(cached or 0), int(prompt or 0))
PY
}

ttft() {
    local w code out=/tmp/ttft_out.json
    : > "$out"
    w=$(curl --noproxy '*' -sS -m 3600 -X POST "$URL/generate" \
            -H 'Content-Type: application/json' --data-binary @"$1" \
            -o "$out" -w '%{time_starttransfer} %{http_code}')
    code=$(awk '{print $2}' <<<"$w")
    if [ "$code" != "200" ]; then
        TT_MS=0; TT_CACHED=-1; TT_PROMPT=0
        echo "# WARN http=$code 请求失败（首token时间无意义）" >&2
        return 1
    fi
    TT_MS=$(awk '{printf "%.0f", $1*1000}' <<<"$w")
    read -r TT_CACHED TT_PROMPT <<<"$(read_stat "$out")"
    return 0
}

flush_srv() {
    local code
    for _ in $(seq 1 20); do
        code=$(curl --noproxy '*' -s -o /dev/null -w '%{http_code}' -m 600 \
                    -X POST "$URL/flush_cache")
        [ "$code" = "200" ] && return 0
        sleep 2
    done
    return 1
}

median() { printf '%s\n' "$@" | sort -n | awk '{a[NR]=$1} END{if(NR==0)print 0; else if(NR%2)print a[(NR+1)/2]; else print int((a[NR/2]+a[NR/2+1])/2)}'; }
minof()  { printf '%s\n' "$@" | sort -n | head -1; }
speedup(){ awk -v c="$1" -v h="$2" 'BEGIN{if(h>0)printf "%.2fx", c/h; else printf "n/a"}'; }

code=$(curl --noproxy '*' -s -o /dev/null -w '%{http_code}' -m 10 "$URL/get_model_info")
if [ "$code" != "200" ]; then
    echo "ERROR: ${URL}/get_model_info -> ${code} : 端口上不是这个 sglang, 或服务没起" >&2
    exit 1
fi

echo "== $LABEL  url=$URL  sizes=[$SIZES]  rounds=$ROUNDS  settle=${SETTLE}s =="
printf "%-7s %9s %7s %9s %7s %9s %7s %8s  %s\n" \
       "size" "cold(ms)" "cold_c" "l1(ms)" "l1_c" "l3-中位" "l3_c" "L3加速" "结论"

while IFS=$'\t' read -r T BODY REAL; do
    [ -z "${BODY:-}" ] && continue

    flush_srv || { echo "$T  flush 失败，跳过" >&2; continue; }
    sleep 2
    if ! ttft "$BODY"; then continue; fi
    cold=$TT_MS; cold_c=$TT_CACHED; real_tok=$TT_PROMPT

    # 不 flush，立刻再打一次：验证 L1/L2 缓存本身是好的（这是最重要的自检）
    if ! ttft "$BODY"; then continue; fi
    l1=$TT_MS; l1_c=$TT_CACHED

    # 等 L2 -> L3 的异步写完成，再清掉 L1/L2；此时命中只可能来自 L3
    sleep "$SETTLE"
    flush_srv || { echo "$T  第二次 flush 失败，跳过" >&2; continue; }
    sleep 2

    hits=(); caches=()
    for _ in $(seq 1 "$ROUNDS"); do
        ttft "$BODY" || break
        hits+=("$TT_MS"); caches+=("$TT_CACHED")
    done
    [ ${#hits[@]} -eq 0 ] && continue

    med=$(median "${hits[@]}")
    mn=$(minof "${hits[@]}")
    cmax=$(printf '%s\n' "${caches[@]}" | sort -n | tail -1)
    sp=$(speedup "$cold" "$med")

    if [ "$cmax" -le 0 ]; then
        verdict="L3 未命中(cached=0)"
    elif awk -v c="$cold" -v m="$med" 'BEGIN{exit !(m < c*0.8)}'; then
        verdict="L3 命中"
    else
        verdict="L3 命中但没变快"
    fi

    printf "%-7s %9s %7s %9s %7s %9s %7s %8s  %s\n" \
           "$T" "$cold" "$cold_c" "$l1" "$l1_c" "$med" "$cmax" "$sp" "$verdict"
    echo "        tokens: resp=$real_tok tokenizer≈$REAL  l3-min=${mn}ms  l3_cached=[${caches[*]}]"
done < <(gen_bodies)


```