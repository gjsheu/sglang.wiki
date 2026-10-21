```shell

#!/usr/bin/env bash
# =============================================================================
# verify_qwen_mooncake.sh — 验证 Qwen + mooncake L3 服务
#   1) 健康检查  2) 基础推理  3) L3 写入生效（master 对象/容量增长）
#   4) 前缀缓存命中  5) 数据完整性（/flush_cache 清 L1/L2 后从 L3 读回校验）
# 用法：bash verify_qwen_mooncake.sh           # 默认包含数据完整性测试
#       SKIP_DEEP=1 bash verify_qwen_mooncake.sh   # 跳过数据完整性测试
# 环境变量：PORT(9827) MASTER_PORT(50052) LOG_DIR(脚本目录/logs)
#
# 注意：数据完整性测试要求 server 用以下参数启动（launch_mooncake_memfabric.sh
# 默认已带）：
#   --enable-cache-report                     # 响应 usage 里返回 cached_tokens
#   --hicache-storage-prefetch-policy wait_complete   # 冷读时等待 L3 prefetch 完成
# =============================================================================
set -eo pipefail

DIR=$(cd "$(dirname "$0")" && pwd)
PORT=${PORT:-9827}
MASTER_PORT=${MASTER_PORT:-50052}
LOG_DIR=${LOG_DIR:-$DIR/logs}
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

# ---------- 5. 数据完整性（L3 读回校验，无需重启） ----------
# 思路：唯一长 prompt 写入 L3 → /flush_cache 清掉 L1/L2（L3 保留）→ 重发同一
# prompt，此时 L1/L2 必然 miss，命中只能来自 L3：
#   1) cached_tokens 应接近满额（允许尾部不满一页）
#   2) 回答与首次逐字一致
# 需要 server 带 --enable-cache-report 与 --hicache-storage-prefetch-policy
# wait_complete（launch_mooncake_memfabric.sh 默认已带）。
echo ""
echo "== 5. 数据完整性（flush 后从 L3 读回） =="
if [ "$SKIP_DEEP" = "1" ]; then
  echo "  [INFO] SKIP_DEEP=1，跳过数据完整性测试"
else
  DEEP_OUT=$(API="$API" MODEL_NAME="${MODEL_NAME:-default}" python3 - <<'PY'
import json, os, sys, time, urllib.request, urllib.error

API = os.environ["API"]
model = os.environ.get("MODEL_NAME") or "default"

def chat(prompt):
    body = json.dumps({"model": model, "messages": [{"role": "user", "content": prompt}],
                       "max_tokens": 16, "temperature": 0}).encode()
    req = urllib.request.Request(API + "/v1/chat/completions", data=body,
                                 headers={"Content-Type": "application/json"})
    d = json.load(urllib.request.urlopen(req, timeout=300))
    u = d.get("usage") or {}
    details = u.get("prompt_tokens_details") or {}
    return d["choices"][0]["message"]["content"], int(u.get("prompt_tokens", 0)), int(details.get("cached_tokens", 0))

def flush():
    req = urllib.request.Request(API + "/flush_cache?timeout=60", method="POST")
    try:
        return urllib.request.urlopen(req, timeout=90).status
    except urllib.error.HTTPError as e:
        return e.code

try:
    import uuid
    prompt = ("Data integrity check %s. " % uuid.uuid4().hex[:12]) + \
             ("Please explain the theory of relativity in simple terms. " * 90)

    r1, pt1, c1 = chat(prompt)
    print(f"BASELINE pt={pt1} cached={c1}")
    if pt1 <= 0 or not r1:
        print("CHECK deep ERROR baseline 请求失败")
        sys.exit(0)
    time.sleep(5)          # 等 write-through 写入 L3

    st = flush()
    print(f"FLUSH http={st}")
    if st not in (200, 201):
        print("CHECK deep ERROR /flush_cache 不可用或失败")
        sys.exit(0)
    time.sleep(3)

    r2, pt2, c2 = chat(prompt)
    print(f"AFTER pt={pt2} cached={c2}")
    if not r2:
        print("CHECK content FAIL 重启后请求失败")
        sys.exit(0)

    # 覆盖判定：允许最后不满一页（page_size 至多 128）
    need = max(1, pt2 - 128)
    if c2 >= need:
        print(f"CHECK coverage PASS L3 读回覆盖 {c2}/{pt2}（≥{need}）")
    else:
        print(f"CHECK coverage FAIL L3 读回覆盖 {c2}/{pt2}（<{need}，检查 --hicache-storage-prefetch-policy wait_complete / 传输层）")

    # 内容判定：temperature=0，响应应逐字一致
    if r2 == r1:
        print("CHECK content PASS 回答与 flush 前一致")
    else:
        print("CHECK content FAIL 回答与 flush 前不一致（数据损坏？）")
except Exception as e:  # noqa: BLE001
    print(f"CHECK deep ERROR {type(e).__name__}: {e}")
PY
)
  echo "$DEEP_OUT" | sed 's/^/  /'
  while IFS= read -r line; do
    case "$line" in
      "CHECK coverage PASS"*) ok "L3 读回覆盖完整（数据完整）" ;;
      "CHECK coverage FAIL"*) bad "L3 读回覆盖不足（L3 数据缺失/传输失败）" ;;
      "CHECK content PASS"*) ok "L3 读回内容与首次一致" ;;
      "CHECK content FAIL"*) bad "L3 读回内容与首次不一致（数据损坏）" ;;
      "CHECK deep ERROR"*) bad "数据完整性测试执行失败" ;;
    esac
  done <<< "$DEEP_OUT"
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