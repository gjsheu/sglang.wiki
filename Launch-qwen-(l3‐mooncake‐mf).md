```shell

#!/usr/bin/env bash
# =============================================================================
# 启动脚本：Qwen + Mooncake L3 backend + MemFabric transport
#
# 前置：
#   - mooncake 已安装（构建时 USE_TENT=ON + USE_MEMFABRIC=ON）
#   - memfabric_hybrid 已安装（需含 batch API：smem_trans_batch_copy 等）
#   - NPU 容器内运行，CANN set_env.sh 可用
#
# 用法：
#   MF_PROTOCOL=device_sdma ./launch_mooncake_memfabric.sh
#   常用可覆盖项：
#     MODEL=/path/to/model   DEVICES=0,1   PORT=9827   MASTER_PORT=50052
#     TP_SIZE=2   MEM_FRACTION=0.6   STORE_PROTOCOL=tcp|ascend   GLOBAL_SEG=8gb
#     SGLANG_EXTRA_ARGS="--disable-cuda-graph"   # A5 上 graph capture 崩时加
#     HICACHE_PREFETCH_POLICY=wait_complete      # 配合 verify 的 L3 读回校验（默认）
# =============================================================================
set -eo pipefail

DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
LOG="$DIR/logs"
mkdir -p "$LOG"

MODEL=${MODEL:-/home/weights/Qwen3-0.6B}
[ -d "$MODEL" ] || { echo "ERROR: 模型目录不存在: $MODEL（用 MODEL=/path 指定）" >&2; exit 1; }
PORT=${PORT:-9827}
MASTER_PORT=${MASTER_PORT:-50052}
MASTER_METRICS_PORT=${MASTER_METRICS_PORT:-9004}
DEVICES=${ASCEND_RT_VISIBLE_DEVICES:-2,3}
MF_PROTOCOL=${MF_PROTOCOL:-device_sdma}     # sdma / device_rdma / host_rdma 等
TP_SIZE=${TP_SIZE:-2}
MEM_FRACTION=${MEM_FRACTION:-0.6}
STORE_PROTOCOL=${STORE_PROTOCOL:-tcp}       # tcp=堆内存；ascend=aclrtMallocHost
GLOBAL_SEG=${GLOBAL_SEG:-8gb}
SGLANG_EXTRA_ARGS=${SGLANG_EXTRA_ARGS:-}

HICACHE_SIZE=${HICACHE_SIZE:-}
if [ -n "$HICACHE_SIZE" ]; then
  HICACHE_ARGS=(--hicache-size "$HICACHE_SIZE")
else
  HICACHE_ARGS=(--hicache-ratio 0.5)
fi

# ---- TENT 配置（内嵌，缺失时自动生成） ----
TENT_CONF="$DIR/tent_memfabric.json"
if [ ! -f "$TENT_CONF" ]; then
  cat > "$TENT_CONF" <<'JSON'
{
    "local_segment_name": "",
    "metadata_type": "p2p",
    "metadata_servers": "127.0.0.1:2379",
    "rpc_server_hostname": "127.0.0.1",
    "rpc_server_port": 0,
    "log_level": "info",
    "transports": {
        "memfabric": {
            "enable": true
        }
    },
    "policy": [
        {
            "name": "memfabric_memory",
            "segment_type": "memory",
            "transports": ["memfabric"]
        }
    ]
}
JSON
  echo "==> 已生成 $TENT_CONF"
fi

# ---- CANN + MemFabric 运行时环境 ----
CANV=""
for c in /usr/local/Ascend/cann-9.1.0/set_env.sh /usr/local/Ascend/ascend-toolkit/latest/set_env.sh; do
  [ -f "$c" ] && CANV="$c" && break
done
[ -n "$CANV" ] || { echo "ERROR: 找不到 CANN set_env.sh" >&2; exit 1; }
# shellcheck disable=SC1090
source "$CANV"

MF_LIB="$(python3 -c 'import memfabric_hybrid, os; print(os.path.join(os.path.dirname(memfabric_hybrid.__file__), "lib"))' 2>/dev/null || true)"
[ -n "$MF_LIB" ] || { echo "ERROR: 未安装 memfabric_hybrid（需含 batch API 的版本）" >&2; exit 1; }
export LD_LIBRARY_PATH="$MF_LIB:$LD_LIBRARY_PATH"
# URMA/RDMA 数据面：未注册内存回退 copy 需要 HBM swap 缓冲（单位 MB）；
# device_urma 不设置会报 "urmaSwapMemoryAllocator_ is not initialized, swap space size: 0"
export MF_HYBM_URMA_SWAP_SPACE_SIZE=${MF_HYBM_URMA_SWAP_SPACE_SIZE:-512}
export MF_HYBM_RDMA_SWAP_SPACE_SIZE=${MF_HYBM_RDMA_SWAP_SPACE_SIZE:-512}
export MC_USE_TENT=1
export MC_TENT_CONF="$TENT_CONF"
export MF_PROTOCOL
export ASCEND_RT_VISIBLE_DEVICES=$DEVICES
export PYTORCH_NPU_ALLOC_CONF="expandable_segments:True"
export HCCL_SOCKET_IFNAME=lo
export GLOO_SOCKET_IFNAME=lo
export PYTHONUNBUFFERED=1
export SGLANG_HICACHE_MOONCAKE_REUSE_TE=0

echo "==> DIR=$DIR"
echo "==> MF_PROTOCOL=$MF_PROTOCOL  store_protocol=$STORE_PROTOCOL  devices=$DEVICES  tp=$TP_SIZE"
echo "==> master=127.0.0.1:$MASTER_PORT  server=:$PORT  model=$MODEL"
[ -n "$SGLANG_EXTRA_ARGS" ] && echo "==> SGLANG_EXTRA_ARGS=$SGLANG_EXTRA_ARGS"

# ---- 1. mooncake master ----
port_in_use() {
  python3 - "$1" <<"PY"
import socket, sys
s = socket.socket()
s.settimeout(0.5)
try:
    s.connect(("127.0.0.1", int(sys.argv[1])))
    print("up"); sys.exit(0)
except OSError:
    sys.exit(1)
PY
}
if port_in_use "$MASTER_PORT"; then
  echo "==> mooncake master 已在端口 $MASTER_PORT 运行，复用"
else
  nohup mooncake_master -rpc_port "$MASTER_PORT" --metrics_port "$MASTER_METRICS_PORT" \
      --eviction_high_watermark_ratio=0.95 > "$LOG/master.log" 2>&1 &
  echo "==> mooncake master pid=$! (rpc $MASTER_PORT, metrics $MASTER_METRICS_PORT)"
  sleep 5
fi

# ---- 2. SGLang server（Mooncake L3 + MemFabric transport） ----
# shellcheck disable=SC2086
nohup python3 -m sglang.launch_server \
  --model-path "$MODEL" \
  --device npu --attention-backend ascend --tp-size "$TP_SIZE" \
  --trust-remote-code \
  --host 0.0.0.0 --port "$PORT" \
  --mem-fraction-static "$MEM_FRACTION" \
  --enable-hierarchical-cache \
  --hicache-io-backend kernel_ascend \
  --hicache-mem-layout layer_first \
  --enable-cache-report \
  --hicache-storage-prefetch-policy "${HICACHE_PREFETCH_POLICY:-wait_complete}" \
  "${HICACHE_ARGS[@]}" $SGLANG_EXTRA_ARGS \
  --hicache-storage-backend mooncake \
  --hicache-storage-backend-extra-config "{\"master_server_address\":\"127.0.0.1:${MASTER_PORT}\",\"metadata_server\":\"P2PHANDSHAKE\",\"protocol\":\"${STORE_PROTOCOL}\",\"global_segment_size\":\"${GLOBAL_SEG}\",\"local_hostname\":\"127.0.0.1\"}" \
  > "$LOG/server.log" 2>&1 &
echo "==> sglang pid=$!  port=$PORT  log=$LOG/server.log"
echo "==> 等待 health（约 1-2 分钟）: curl -s http://127.0.0.1:$PORT/health"


```