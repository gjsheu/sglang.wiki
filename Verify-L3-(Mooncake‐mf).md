```shell

#!/usr/bin/env bash
# =============================================================================
# verify_qwen_mooncake.sh — 验证 Qwen + mooncake L3 服务
#   1) 健康检查  2) 基础推理  3) L3 写入生效（master 对象/容量增长） 4) 前缀缓存命中
# 用法：bash verify_qwen_mooncake.sh
# 环境变量：PORT(9827) MASTER_PORT(50052) LOG_DIR(脚本目录/logs)
# =============================================================================
set -eo pipefail

DIR=$(cd "$(dirname "$0")" && pwd)
PORT=${PORT:-9827}
MASTER_PORT=${MASTER_PORT:-50052}
LOG_DIR=${LOG_DIR:-$DIR/logs}

PASS=0; FAIL=0
ok()  { echo "  [PASS] $*"; PASS=$((PASS+1)); }
bad() { echo "  [FAIL] $*"; FAIL=$((FAIL+1)); }

API="http://127.0.0.1:${PORT}"
MODEL_NAME="$(curl -s -m 3 "$API/v1/models" 2>/dev/null | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["data"][0]["id"])' 2>/dev/null || echo "")"

echo "=============================================="
echo " Qwen + Mooncake L3 验证 (server :$PORT, master :$MASTER_PORT)"
echo "=============================================="

# ---------- 1. 健康检查 ----------
echo ""
echo "== 1. 健康检查 =="
HEALTH=0
for i in $(seq 1 20); do
  code=$(curl -s -o /dev/null -w "%{http_code}" -m 3 "$API/health" || true)
  if [ "$code" = "200" ]; then HEALTH=1; break; fi
  sleep 2
done
if [ "$HEALTH" = "1" ]; then ok "/health = 200"; else bad "/health 不可用（$code）"; fi

# ---------- 2. 基础推理 ----------
echo ""
echo "== 2. 基础推理 =="
RESP=$(curl -s -m 120 "$API/v1/chat/completions" -H "Content-Type: application/json" \
  -d "{\"model\":\"${MODEL_NAME:-default}\",\"messages\":[{\"role\":\"user\",\"content\":\"Say hello in one short sentence.\"}],\"max_tokens\":24,\"temperature\":0}" 2>/dev/null || true)
CONTENT=$(echo "$RESP" | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["choices"][0]["message"]["content"][:60].replace("\n"," "))' 2>/dev/null || true)
if [ -n "$CONTENT" ]; then ok "推理返回: $CONTENT"; else bad "推理失败（见 server.log）"; fi

# ---------- 3. L3 写入生效 ----------
echo ""
echo "== 3. L3 写入（mooncake master 对象增长） =="
keys() { grep -ao "Keys: [0-9]*" "$LOG_DIR/master.log" 2>/dev/null | tail -1 | awk '{print $2}' || echo 0; }
storage() { grep -ao "Mem Storage: [0-9.]* [A-Z]*" "$LOG_DIR/master.log" 2>/dev/null | tail -1 || echo "?"; }
BEFORE=$(keys); BEFORE_S=$(storage)
echo "  请求前: Keys=${BEFORE:-0}, ${BEFORE_S}"
PROMPT=$(python3 - <<'PY'
print("Please explain the theory of relativity in simple terms. " * 20)
PY
)
for i in 1 2; do
  curl -s -m 180 "$API/v1/chat/completions" -H "Content-Type: application/json" \
    -d "{\"model\":\"${MODEL_NAME:-default}\",\"messages\":[{\"role\":\"user\",\"content\":\"${PROMPT}\"}],\"max_tokens\":8,\"temperature\":0}" >/dev/null 2>&1 || true
  sleep 2
done
sleep 15   # 等 master 指标刷新（10s 周期）
AFTER=$(keys); AFTER_S=$(storage)
echo "  请求后: Keys=${AFTER:-0}, ${AFTER_S}"
if [ "${AFTER:-0}" -gt "${BEFORE:-0}" ] 2>/dev/null; then
  ok "L3 对象增长: Keys $BEFORE -> $AFTER"
else
  bad "L3 对象未增长（Keys $BEFORE -> $AFTER），见 $LOG_DIR/master.log"
fi

# ---------- 4. 前缀缓存命中 ----------
echo ""
echo "== 4. 重复请求（前缀缓存命中） =="
curl -s -m 180 "$API/v1/chat/completions" -H "Content-Type: application/json" \
  -d "{\"model\":\"${MODEL_NAME:-default}\",\"messages\":[{\"role\":\"user\",\"content\":\"${PROMPT}\"}],\"max_tokens\":8,\"temperature\":0}" >/dev/null 2>&1 || true
sleep 3
CACHED=$(grep -a "Prefill batch" "$LOG_DIR/server.log" 2>/dev/null | tail -1 | grep -o "#cached-token: [0-9]*" | awk '{print $2}' || echo 0)
if [ "${CACHED:-0}" -gt 0 ] 2>/dev/null; then
  ok "重复请求命中前缀缓存: cached-token=$CACHED"
else
  echo "  [INFO] 重复请求 cached-token=$CACHED（可能仍走 L1/L2，非致命）"
fi

# ---------- 汇总 ----------
echo ""
echo "=============================================="
if [ "$FAIL" = "0" ]; then
  echo " 结果: $PASS 项通过, 0 项失败 ✅"
  exit 0
else
  echo " 结果: $PASS 项通过, $FAIL 项失败 ❌（详见 $LOG_DIR/）"
  exit 1
fi


```