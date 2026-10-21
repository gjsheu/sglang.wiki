```shell

#!/usr/bin/env bash
# =============================================================================
# verify_qwen_mooncake.sh — 验证 Qwen + mooncake L3 服务
#   1) 健康检查  2) 基础推理  3) L3 写入生效（master 对象/容量增长）
#   4) 前缀缓存命中  5) 数据完整性（重启清 L1/L2 后从 L3 读回校验）
# 用法：bash verify_qwen_mooncake.sh           # 默认包含数据完整性测试（会重启一次 server）
#       SKIP_DEEP=1 bash verify_qwen_mooncake.sh   # 跳过数据完整性测试
# 环境变量：PORT(9827) MASTER_PORT(50052) LOG_DIR(脚本目录/logs)
#           RESTART_CMD  重启 server 的命令（默认用同目录 launch_mooncake_memfabric.sh）
#           DEEP_TIMEOUT 重启后等待 health 的秒数（默认 300）
# =============================================================================
set -eo pipefail

DIR=$(cd "$(dirname "$0")" && pwd)
PORT=${PORT:-9827}
MASTER_PORT=${MASTER_PORT:-50052}
LOG_DIR=${LOG_DIR:-$DIR/logs}
DEEP_TIMEOUT=${DEEP_TIMEOUT:-300}
RESTART_CMD=${RESTART_CMD:-}
SKIP_DEEP=${SKIP_DEEP:-0}

PASS=0; FAIL=0
ok()  { echo "  [PASS] $*"; PASS=$((PASS+1)); }
bad() { echo "  [FAIL] $*"; FAIL=$((FAIL+1)); }

API="http://127.0.0.1:${PORT}"
MODEL_NAME="$(curl -s -m 3 "$API/v1/models" 2>/dev/null | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["data"][0]["id"])' 2>/dev/null || echo "")"

wait_health() {
  local n=$1 i
  for i in $(seq 1 "$n"); do
    code=$(curl -s -o /dev/null -w "%{http_code}" -m 3 "$API/health" || true)
    if [ "$code" = "200" ]; then return 0; fi
    sleep 2
  done
  return 1
}

echo "=============================================="
echo " Qwen + Mooncake L3 验证 (server :$PORT, master :$MASTER_PORT)"
echo "=============================================="

# ---------- 1. 健康检查 ----------
echo ""
echo "== 1. 健康检查 =="
if wait_health 20; then ok "/health = 200"; else bad "/health 不可用（超时）"; fi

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

# ---------- 5. 数据完整性（L3 读回校验） ----------
# 思路：写入一段唯一前缀的 KV 到 L3 → 重启 server（L1/L2 池清空，L3 保留）
#       → 再发同一请求，必须命中 L3（cached-token 接近满额）且回答与重启前一致。
# 任何 L3 slice 丢失/损坏都会表现为 cached-token 偏低或回答不一致。
echo ""
echo "== 5. 数据完整性（重启后从 L3 读回） =="
if [ "$SKIP_DEEP" = "1" ]; then
  echo "  [INFO] SKIP_DEEP=1，跳过数据完整性测试"
else
  DEEP_CMD="$RESTART_CMD"
  if [ -z "$DEEP_CMD" ] && [ -x "$DIR/launch_mooncake_memfabric.sh" ]; then
    DEEP_CMD="bash $DIR/launch_mooncake_memfabric.sh"
  fi
  if [ -z "$DEEP_CMD" ]; then
    echo "  [SKIP] 未找到 RESTART_CMD / 同目录 launch_mooncake_memfabric.sh，无法重启 server 做 L3 读回"
  else
    # 唯一长 prompt（避免与其他测试的缓存混淆）
    UNIQ=$(python3 -c 'import uuid; print(uuid.uuid4().hex[:12])')
    DPROMPT="Data integrity check $UNIQ. " && DPROMPT+=$(python3 -c 'print("The quick brown fox jumps over the lazy dog. " * 40)')
    DREQ() {
      curl -s -m 180 "$API/v1/chat/completions" -H "Content-Type: application/json" \
        -d "{\"model\":\"${MODEL_NAME:-default}\",\"messages\":[{\"role\":\"user\",\"content\":\"${DPROMPT}\"}],\"max_tokens\":16,\"temperature\":0}"
    }
    R1_JSON=$(DREQ 2>/dev/null || true)
    R1=$(echo "$R1_JSON" | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["choices"][0]["message"]["content"])' 2>/dev/null || true)
    PT=$(echo "$R1_JSON" | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d.get("usage",{}).get("prompt_tokens",0))' 2>/dev/null || echo 0)
    if [ -z "$R1" ] || [ "${PT:-0}" -le 0 ] 2>/dev/null; then
      bad "数据完整性: 基线请求失败（无回答或 prompt_tokens=0，见 server.log）"
    else
      echo "  基线请求完成: prompt_tokens=$PT, 回答已保存"
      sleep 5   # 等 L3 写入

      # 重启 server（L1/L2 清空；master 复用，L3 数据保留）
      echo "  重启 server（$DEEP_CMD）..."
      pkill -f "sglang.launch_server" 2>/dev/null || true
      sleep 3
      nohup bash -c "$DEEP_CMD" >/dev/null 2>&1 &
      if wait_health "$DEEP_TIMEOUT"; then
        ok "server 重启成功（health=200）"
      else
        bad "server 重启失败（${DEEP_TIMEOUT}s 内 health 未就绪，见 server.log）"
      fi

      # 重启后同一 prompt：应命中 L3
      R2_JSON=$(DREQ 2>/dev/null || true)
      R2=$(echo "$R2_JSON" | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["choices"][0]["message"]["content"])' 2>/dev/null || true)
      sleep 3
      L3HIT=$(grep -a "Prefill batch" "$LOG_DIR/server.log" 2>/dev/null | tail -1 | grep -o "#cached-token: [0-9]*" | awk '{print $2}' || echo 0)
      echo "  重启后请求: cached-token=${L3HIT:-0}（prompt_tokens=$PT）"

      # 判定 1：回答与重启前一致（temperature=0 应确定）
      if [ -n "$R2" ] && [ "$R2" = "$R1" ]; then
        ok "L3 读回内容与重启前一致（完整性 OK）"
      else
        bad "L3 读回内容与重启前不一致（数据损坏/不完整）"
      fi

      # 判定 2：L3 命中接近满额（丢失 slice 会表现为 cached-token 偏低）
      NEED=$(python3 -c "print(int($PT * 0.9))")
      if [ "${L3HIT:-0}" -ge "$NEED" ] 2>/dev/null; then
        ok "L3 读回覆盖 ${L3HIT}/${PT} tokens（≥90%，数据完整）"
      else
        bad "L3 读回仅 ${L3HIT:-0}/${PT} tokens（<90%，存在 slice 缺失——检查 fallback/注册）"
      fi
    fi
  fi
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