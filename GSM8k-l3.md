```shell

#!/usr/bin/env bash
# =============================================================================
# gsm8k_accuracy.sh —— 只做 GSM8K 精度验证（单文件，无其它依赖）
#
# 用法：
#   BASE_URL=http://127.0.0.1:8001 GSM_NUM=200 bash gsm8k_accuracy.sh
#   FLUSH=1 BASE_URL=http://127.0.0.1:8001 bash gsm8k_accuracy.sh   # 顺带做 flush 前后对比
#
# 环境变量：
#   BASE_URL      服务地址（默认 http://127.0.0.1:${PORT}）
#   PORT          仅用于拼 BASE_URL（默认 8001）
#   GSM_NUM       题数（默认 200）
#   GSM_THREADS   并发（默认 16）
#   GSM_MAXTOK    每题最大生成 token（默认 512）
#   GSM_SHOTS     few-shot 数（默认 5）
#   GSM_API       chat | completion | generate（默认 chat）
#   GSM_CHAT_KWARGS  chat 模板参数；Qwen3 传 '{"enable_thinking": false}'，其它一般留空
#   GSM_DATA      gsm8k test.jsonl 的本地路径（离线环境必填）
#   FLUSH         1 = 跑完第一遍后 POST /flush_cache 再跑一遍，比较 |Δscore|（默认 0）
#   ACC_MIN       分数下限（默认 0.0，即不判）
#   ACC_TOL       前后 |Δscore| 上限（默认 0.03）
#   LOG_DIR       日志目录（默认 ./gsm8k_logs/<时间戳>）
# =============================================================================
set -uo pipefail

DIR=$(cd "$(dirname "$0")" && pwd)
PORT=${PORT:-8001}
BASE_URL=${BASE_URL:-http://127.0.0.1:${PORT}}
GSM_NUM=${GSM_NUM:-200}
GSM_THREADS=${GSM_THREADS:-16}
GSM_MAXTOK=${GSM_MAXTOK:-512}
GSM_SHOTS=${GSM_SHOTS:-5}
GSM_API=${GSM_API:-chat}
GSM_CHAT_KWARGS=${GSM_CHAT_KWARGS:-}
GSM_DATA=${GSM_DATA:-}
FLUSH=${FLUSH:-0}
ACC_MIN=${ACC_MIN:-0.0}
ACC_TOL=${ACC_TOL:-0.03}
LOG_DIR=${LOG_DIR:-$DIR/gsm8k_logs/$(date +%Y%m%d_%H%M%S)}
mkdir -p "$LOG_DIR"

echo "=============================================="
echo " GSM8K 精度验证"
echo "   url=$BASE_URL  num=$GSM_NUM  threads=$GSM_THREADS  api=$GSM_API"
echo "   max_tokens=$GSM_MAXTOK  shots=$GSM_SHOTS  flush=$FLUSH"
echo "   log=$LOG_DIR"
echo "=============================================="

if [ -n "$GSM_DATA" ] && [ ! -f "$GSM_DATA" ]; then
  echo "[FAIL] GSM_DATA=$GSM_DATA 不存在" >&2
  exit 1
fi

run_once() {
  local tag=$1 log="$LOG_DIR/gsm8k_${tag}.log"
  local extra=()
  if [ "$GSM_API" = "chat" ] && [ -n "$GSM_CHAT_KWARGS" ]; then
    extra=(--chat-template-kwargs "$GSM_CHAT_KWARGS")
  fi
  local data_args=()
  if [ -n "$GSM_DATA" ]; then
    data_args=(--gsm8k-data-path "$GSM_DATA")
  fi
  echo "  --- [$tag] 开始 ---"
  python3 -m sglang.test.run_eval \
    --base-url "$BASE_URL" \
    --eval-name gsm8k \
    --api "$GSM_API" \
    ${extra[@]+"${extra[@]}"} \
    ${data_args[@]+"${data_args[@]}"} \
    --num-shots "$GSM_SHOTS" \
    --num-examples "$GSM_NUM" \
    --num-threads "$GSM_THREADS" \
    --max-tokens "$GSM_MAXTOK" \
    > "$log" 2>&1
  local rc=$?
  local score
  score=$(grep -aoE "^Score: [0-9.]+" "$log" | tail -1 | grep -oE "[0-9.]+" || true)
  if [ -z "${score:-}" ]; then
    echo "  [FAIL] [$tag] 没拿到 score（rc=$rc），日志尾部："
    tail -n 20 "$log" | sed 's/^/    /'
    return 2
  fi
  echo "  score[$tag] = $score"
  echo "$score" > "$LOG_DIR/score_${tag}.txt"
  return 0
}

FAIL=0
run_once initial || FAIL=1
S1=$(cat "$LOG_DIR/score_initial.txt" 2>/dev/null || true)

S2=""
if [ "$FLUSH" = "1" ]; then
  echo "  --- POST /flush_cache（清 device+host 缓存）---"
  curl -s -X POST "$BASE_URL/flush_cache?timeout=60" -m 120 -o /dev/null \
    -w "  flush http=%{http_code}\n" || true
  sleep 15
  run_once cached || FAIL=1
  S2=$(cat "$LOG_DIR/score_cached.txt" 2>/dev/null || true)
fi

echo ""
echo "=============================================="
if [ -n "${S1:-}" ]; then
  echo " initial score = $S1"
else
  echo " initial score = <未得到>"
  FAIL=1
fi
if [ -n "${S2:-}" ]; then
  echo " cached  score = $S2"
  DELTA_RC=0
  python3 - "$S1" "$S2" "$ACC_MIN" "$ACC_TOL" <<'PY' || DELTA_RC=$?
import sys
a, b, lo, tol = float(sys.argv[1]), float(sys.argv[2]), float(sys.argv[3]), float(sys.argv[4])
d = abs(a - b)
print(f" |Δscore| = {d:.4f}  (threshold {tol})")
print(f" both >= {lo}: {a >= lo and b >= lo}")
sys.exit(0 if (a >= lo and b >= lo and d < tol) else 1)
PY
  [ "$DELTA_RC" = "0" ] || FAIL=1
elif [ -n "${S1:-}" ] && [ "$ACC_MIN" != "0.0" ]; then
  python3 -c "import sys; sys.exit(0 if float('$S1') >= float('$ACC_MIN') else 1)" || FAIL=1
fi
echo " 日志目录: $LOG_DIR"
if [ "$FAIL" = "0" ]; then echo " 结果: PASS ✅"; else echo " 结果: FAIL ❌"; fi
echo "=============================================="
[ "$FAIL" = "0" ] || exit 1


```