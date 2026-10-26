```shell

#!/bin/bash
# 三段测量：cold / L1 命中 / 每轮 flush 后（缓存清空，命中只能来自 L3）
#   bash ttft_l3_probe.sh mooncake
#   LABEL=memcache URL=http://127.0.0.1:9827 SIZES="1024 2048" ROUNDS=3 bash ttft_l3_probe.sh
set -uo pipefail

LABEL=${1:-${LABEL:-test}}
URL=${URL:-http://127.0.0.1:30000}
SIZES=${SIZES:-"1024 2048"}
ROUNDS=${ROUNDS:-3}
COLD_REPS=${COLD_REPS:-2}
SETTLE=${SETTLE:-15}

mkbody() {
    SIZE="$1" SALT="$2" OUT="$3" python3 - <<'PY'
import json, os
size, salt = int(os.environ["SIZE"]), int(os.environ["SALT"])
# 直接构造 input_ids：不经 tokenizer，token 数精确、也不依赖 transformers
ids = [1000 + salt % 90000, 1000 + (salt * 7) % 90000] + \
      [1000 + (i * 37) % 90000 for i in range(max(1, size - 2))]
body = {"input_ids": ids,
        "sampling_params": {"max_new_tokens": 1, "temperature": 0},
        "stream": True, "stream_options": {"include_usage": True}}
json.dump(body, open(os.environ["OUT"], "w"))
PY
}

req() {
    URL="$URL" python3 - "$1" <<'PY'
import json, os, sys, time, urllib.request
url = os.environ["URL"].rstrip("/") + "/generate"
data = open(sys.argv[1], "rb").read()
req = urllib.request.Request(url, data=data, headers={"Content-Type": "application/json"})
t0 = time.time()
first = cached = prompt = None
try:
    with urllib.request.urlopen(req, timeout=900) as r:
        for raw in r:
            s = raw.decode("utf-8", "replace").strip()
            if not s:
                continue
            if s.startswith("data:"):
                s = s[5:].strip()
            if s in ("", "[DONE]"):
                continue
            try:
                d = json.loads(s)
            except Exception:
                continue
            mi = d.get("meta_info") or {}
            if prompt is None and "prompt_tokens" in mi:
                prompt, cached = mi.get("prompt_tokens"), mi.get("cached_tokens")
            if first is None and d.get("text"):
                first = time.time() - t0
            if first is not None and prompt is not None:
                break
except Exception as e:
    print(f"0 -1 0")
    print(f"# ERR {type(e).__name__}: {e}", file=sys.stderr)
    sys.exit(3)
print(f"{int(round((first or 0) * 1000))} {int(cached or 0)} {int(prompt or 0)}")
PY
}

ttft() {
    local out
    out=$(req "$1") || { TT_MS=-1; TT_CACHED=-1; TT_PROMPT=0; return 1; }
    read -r TT_MS TT_CACHED TT_PROMPT <<<"$out"
    [ "$TT_MS" -lt 0 ] && return 1
    return 0
}

flush_srv() {
    local code
    for _ in $(seq 1 20); do
        code=$(curl --noproxy '*' -s -o /dev/null -w '%{http_code}' -m 600 -X POST "$URL/flush_cache")
        [ "$code" = "200" ] && return 0
        sleep 1
    done
    return 1
}

median() { printf '%s\n' "$@" | sort -n | awk '{a[NR]=$1} END{if(NR==0)print 0; else if(NR%2)print a[(NR+1)/2]; else print int((a[NR/2]+a[NR/2+1])/2)}'; }
minof()  { printf '%s\n' "$@" | sort -n | head -1; }
speedup(){ awk -v c="$1" -v h="$2" 'BEGIN{if(h>0)printf "%.2fx", c/h; else printf "n/a"}'; }

code=$(curl --noproxy '*' -s -o /dev/null -w '%{http_code}' -m 10 "$URL/get_model_info")
[ "$code" != "200" ] && code=$(curl --noproxy '*' -s -o /dev/null -w '%{http_code}' -m 10 "$URL/model_info")
if [ "$code" != "200" ]; then
    echo "ERROR: ${URL} 不是可用的 sglang（/model_info -> ${code}）" >&2
    exit 1
fi

WARMBODY=/tmp/l3warm.json
printf '%s' '{"text":"warmup probe, ignore this prefix.","sampling_params":{"max_new_tokens":1},"stream":true}' > "$WARMBODY"
if ttft "$WARMBODY"; then
    echo "# warmup(丢弃，独立前缀): ${TT_MS}ms cached=${TT_CACHED}"
fi

echo "== $LABEL  url=$URL  sizes=[$SIZES]  rounds=$ROUNDS  settle=${SETTLE}s =="
printf "%-6s %9s %6s %9s %6s %9s %6s %8s  %s\n" \
       "size" "cold(ms)" "cold_c" "l1(ms)" "l1_c" "l3-中位" "l3_c" "L3加速" "结论"

for T in $SIZES; do
    BODY=/tmp/l3body_${T}.json
    cbest=""; cbest_c=""
    for rep in $(seq 1 "$COLD_REPS"); do
        mkbody "$T" "$RANDOM$rep" "$BODY"
        flush_srv || break
        sleep 1
        ttft "$BODY" || continue
        if [ -z "$cbest" ] || [ "$TT_MS" -lt "$cbest" ]; then cbest=$TT_MS; cbest_c=$TT_CACHED; fi
        real_tok=$TT_PROMPT
    done
    [ -z "$cbest" ] && continue
    cold=$cbest; cold_c=$cbest_c

    ttft "$BODY" || continue
    l1=$TT_MS; l1_c=$TT_CACHED

    sleep "$SETTLE"

    hits=(); caches=()
    for _ in $(seq 1 "$ROUNDS"); do
        flush_srv || break
        sleep 1
        ttft "$BODY" || break
        hits+=("$TT_MS"); caches+=("$TT_CACHED")
    done
    [ ${#hits[@]} -eq 0 ] && continue

    med=$(median "${hits[@]}")
    mn=$(minof "${hits[@]}")
    cmin=$(printf '%s\n' "${caches[@]}" | sort -n | head -1)
    sp=$(speedup "$cold" "$med")

    if [ "$cmin" -le 0 ]; then
        verdict="L3 未命中(cached=0)"
    elif awk -v l="$l1" -v m="$med" 'BEGIN{exit !(m < l*1.15)}'; then
        verdict="疑似 flush 未生效(L3 与 L1 同速)"
    elif awk -v c="$cold" -v m="$med" 'BEGIN{exit !(m < c*0.8)}'; then
        verdict="L3 命中"
    else
        verdict="L3 命中但没变快"
    fi

    printf "%-6s %9s %6s %9s %6s %9s %6s %8s  %s\n" \
           "$T" "$cold" "$cold_c" "$l1" "$l1_c" "$med" "$cmin" "$sp" "$verdict"
    echo "        tokens: resp=$real_tok  l3-min=${mn}ms  l3_cached=[${caches[*]}]"
done


```