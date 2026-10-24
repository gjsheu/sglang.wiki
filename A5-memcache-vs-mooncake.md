```shell

#!/bin/bash
# L3 命中 TTFT 测试（服务你自己起，本脚本只测）
#   bash ttft_a5.sh mooncake
#   LABEL=memcache URL=http://141.61.41.195:30000 SIZES="8192 16384 32768" ROUNDS=3 bash ttft_a5.sh
# 环境变量：LABEL URL MODEL SIZES ROUNDS SETTLE
set -uo pipefail
LABEL=${1:-${LABEL:-test}}
URL=${URL:-http://141.61.41.195:30000}
MODEL=${MODEL:-/mnt/share/w00936111/GLM-5.2-W8A8C8-mxfp8}
SIZES=${SIZES:-"8192 16384 32768"}
ROUNDS=${ROUNDS:-3}
SETTLE=${SETTLE:-20}
BODY=/tmp/ttft_body.json

mkbody() {  # $1=目标 token 数  $2=salt -> 生成请求体
    python3 - "$1" "$2" "$MODEL" "$BODY" <<'PY'
import json, sys
tgt, salt, model, out = int(sys.argv[1]), sys.argv[2], sys.argv[3], sys.argv[4]
seed = ("In a distant observatory the astronomer catalogued every variable star "
        "while the quantum computer simulated turbulence in a cryogenic chamber. ")
prompt = (salt + " " if salt else "") + seed * max(1, tgt // 20)
body = {"sampling_params": {"max_new_tokens": 1, "temperature": 0},
        "stream": True, "stream_options": {"include_usage": True}}
try:
    from transformers import AutoTokenizer
    tok = AutoTokenizer.from_pretrained(model)
    body["input_ids"] = tok.encode(prompt)
except Exception:
    body["text"] = prompt
json.dump(body, open(out, "w"))
PY
}

ttft() {  # 发一次流式请求，输出 "首token毫秒 cached"
    local t0 ms line cached
    t0=$(python3 -c 'import time;print(int(time.time()*1e6))')
    line=$(curl -sN -m 3600 -X POST "$URL/generate" -H "Content-Type: application/json" \
             --data-binary @"$BODY" | head -1)
    ms=$(( ($(python3 -c 'import time;print(int(time.time()*1e6))') - t0) / 1000 ))
    cached=$(echo "$line" | grep -o '"cached_tokens":[0-9]*' | head -1 | cut -d: -f2)
    echo "$ms ${cached:-0}"
}

flush_srv() {
    for _ in $(seq 1 30); do
        code=$(curl -s -o /dev/null -w "%{http_code}" -m 600 -X POST "$URL/flush_cache")
        [ "$code" = "200" ] && return 0
        sleep 2
    done
    return 1
}

echo "== $LABEL  url=$URL  sizes=[$SIZES]  rounds=$ROUNDS =="
printf "%-8s %10s %10s %10s %8s  %s\n" "size" "cold(ms)" "hit-中位" "hit-最小" "加速" "cached_tokens"
for T in $SIZES; do
    mkbody "$T" "s$RANDOM"
    flush_srv || { echo "$T flush失败"; continue; }
    sleep 2
    read -r cold _ <<<"$(ttft)"
    sleep "$SETTLE"
    hits=(); caches=()
    for _ in $(seq 1 "$ROUNDS"); do
        flush_srv || break
        sleep 2
        read -r v c <<<"$(ttft)"
        hits+=("$v"); caches+=("$c")
    done
    [ ${#hits[@]} -eq 0 ] && continue
    med=$(printf '%s\n' "${hits[@]}" | sort -n | awk '{a[NR]=$1} END{print (NR%2? a[(NR+1)/2] : (a[NR/2]+a[NR/2+1])/2)}')
    mn=$(printf '%s\n' "${hits[@]}" | sort -n | head -1)
    sp=$(awk -v c="$cold" -v h="$med" 'BEGIN{printf "%.2fx", c/h}')
    printf "%-8s %10s %10s %10s %8s  %s\n" "$T" "$cold" "$med" "$mn" "$sp" "$(echo "${caches[@]}")"
done


```