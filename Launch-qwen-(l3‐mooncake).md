```shell

#!/usr/bin/env bash
# =============================================================================
# launch_qwen_mooncake.sh — 拉起 Qwen 服务（mooncake 作为 L3 后端）
# 用法（容器内）：
#   MODEL=/path/to/Qwen bash launch_qwen_mooncake.sh
# 可选环境变量：
#   MODEL         模型路径（默认自动找 /home/weights/Qwen3-0.6B 等）
#   PORT          SGLang 端口（默认 9827）
#   MASTER_PORT   mooncake master 端口（默认 50052）
#   MASTER_METRICS_PORT  master metrics 端口（默认 9004）
#   DEVICES       ASCEND_RT_VISIBLE_DEVICES（默认 2,3）
#   TP_SIZE       （默认 2）
#   HICACHE_RATIO host 池比例（默认 0.5）
#   HICACHE_IO    io backend（默认 kernel_ascend）
#   GLOBAL_SEGMENT  mooncake 客户端贡献段（默认 8gb）
#   EXTRA_SERVER_ARGS  追加参数（原样传给 launch_server）
# =============================================================================
set -eo pipefail

DIR=$(cd "$(dirname "$0")" && pwd)
LOG=$DIR/logs
mkdir -p "$LOG"

MODEL=${MODEL:-}
PORT=${PORT:-9827}
MASTER_PORT=${MASTER_PORT:-50052}
MASTER_METRICS_PORT=${MASTER_METRICS_PORT:-9004}
DEVICES=${DEVICES:-2,3}
TP_SIZE=${TP_SIZE:-2}
HICACHE_RATIO=${HICACHE_RATIO:-0.5}
HICACHE_IO=${HICACHE_IO:-kernel_ascend}
GLOBAL_SEGMENT=${GLOBAL_SEGMENT:-8gb}
EXTRA_SERVER_ARGS=${EXTRA_SERVER_ARGS:-}

info() { echo -e "[$(date +%H:%M:%S)] \033[32m[INFO]\033[0m $*"; }
warn() { echo -e "[$(date +%H:%M:%S)] \033[33m[WARN]\033[0m $*"; }
die()  { echo -e "[$(date +%H:%M:%S)] \033[31m[ERROR]\033[0m $*" >&2; exit 1; }

# ---------- 模型 ----------
if [ -z "$MODEL" ]; then
  for c in /home/weights/Qwen3-0.6B /mnt/share/gjs/hicache/Qwen3-0.6B /workspace/Qwen3-0.6B; do
    [ -d "$c" ] && MODEL="$c" && break
  done
fi
[ -n "$MODEL" ] && [ -d "$MODEL" ] || die "模型不存在，请用 MODEL=/path/to/Qwen 指定（当前: '${MODEL:-未设置}'）"

# ---------- CANN ----------
CANN_ENV=""
for c in /usr/local/Ascend/cann-9.1.0/set_env.sh /usr/local/Ascend/ascend-toolkit/latest/set_env.sh; do
  [ -f "$c" ] && CANN_ENV="$c" && break
done
[ -n "$CANN_ENV" ] || die "找不到 CANN set_env.sh（需在 NPU 容器内运行）"
# shellcheck disable=SC1090
source "$CANN_ENV"

export ASCEND_RT_VISIBLE_DEVICES=$DEVICES
export PYTORCH_NPU_ALLOC_CONF="expandable_segments:True"
export HCCL_SOCKET_IFNAME=lo
export GLOO_SOCKET_IFNAME=lo
export PYTHONUNBUFFERED=1
export SGLANG_HICACHE_MOONCAKE_REUSE_TE=0

port_in_use() {
  python3 - "$1" <<'PY'
import socket, sys
s = socket.socket(); s.settimeout(0.5)
try:
    s.connect(("127.0.0.1", int(sys.argv[1]))); sys.exit(0)
except OSError:
    sys.exit(1)
PY
}

info "模型: $MODEL | devices: $DEVICES | master: $MASTER_PORT | server: $PORT"

# ---------- 1. mooncake master ----------
if port_in_use "$MASTER_PORT"; then
  info "mooncake master 已在 $MASTER_PORT 运行，复用"
else
  nohup mooncake_master -rpc_port "$MASTER_PORT" --metrics_port "$MASTER_METRICS_PORT" \
      --eviction_high_watermark_ratio=0.95 > "$LOG/master.log" 2>&1 &
  info "mooncake master 启动中 (pid=$!)..."
  sleep 5
fi
port_in_use "$MASTER_PORT" || die "mooncake master 未就绪，见 $LOG/master.log"

# ---------- 2. SGLang server ----------
EXTRA_CONFIG="{\"master_server_address\":\"127.0.0.1:${MASTER_PORT}\",\"metadata_server\":\"P2PHANDSHAKE\",\"protocol\":\"tcp\",\"global_segment_size\":\"${GLOBAL_SEGMENT}\",\"local_hostname\":\"127.0.0.1\"}"
nohup python3 -m sglang.launch_server \
  --model-path "$MODEL" \
  --device npu --attention-backend ascend --tp-size "$TP_SIZE" \
  --trust-remote-code \
  --host 0.0.0.0 --port "$PORT" \
  --mem-fraction-static 0.6 \
  --enable-hierarchical-cache \
  --hicache-io-backend "$HICACHE_IO" \
  --hicache-mem-layout layer_first \
  --hicache-ratio "$HICACHE_RATIO" \
  --hicache-storage-backend mooncake \
  --hicache-storage-backend-extra-config "$EXTRA_CONFIG" \
  $EXTRA_SERVER_ARGS \
  > "$LOG/server.log" 2>&1 &
info "SGLang 启动中 (pid=$!)  日志: $LOG/server.log"

# ---------- 3. 等待就绪 ----------
for i in $(seq 1 120); do
  code=$(curl -s -o /dev/null -w "%{http_code}" -m 3 "http://127.0.0.1:${PORT}/health" || true)
  if [ "$code" = "200" ]; then
    info "服务已就绪 ✅ health=200"
    info "验证: bash $(dirname "$0")/verify_qwen_mooncake.sh"
    exit 0
  fi
  sleep 3
done
die "服务 6 分钟内未就绪，见 $LOG/server.log"

```