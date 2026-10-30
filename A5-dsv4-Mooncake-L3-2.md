```shell

#!/usr/bin/env bash
# =============================================================================
# 双机启动脚本：两台 A5 各起一个独立的 DeepSeek-V4 (dsv4) 服务，
#               共用一个 mooncake master 作为 HiCache L3（可跨机复用 KV）。
#
# 与单机版的差异（其余参数保持一致即可）：
#   1. mooncake master 只在 node0 起；唯一在 node0 上还起了 master 进程。
#   2. master_server_address = $NODE0_IP:$MASTER_PORT（不是 127.0.0.1）。
#   3. local_hostname = 本机真实 IP（P2PHANDSHAKE 靠它对外通告传输端点）。
#   4. --host 绑定本机 IP（默认）；config_prefix 两台必须显式一致。
#   5. node1 启动前先等 node0 的 master 端口可达，避免服务起在还没 master 时。
#
# 两台必须完全一致的项：MODEL / TP_SIZE / DP_SIZE / PAGE_SIZE / CONFIG_PREFIX /
# 量化方式。keys 由"前缀 token 的页级 hash 链 + config_prefix"组成，不含权重，
# 所以不同 checkpoint 但同前缀也会误命中 —— 换模型务必换 CONFIG_PREFIX。
#
# 用法（两台各跑一次，先 node0 再 node1）：
#   NODE0_IP=192.168.25.216 ./launch_dsv4_a5_2node_mooncake.sh
#   NODE0_IP=192.168.25.216 ./launch_dsv4_a5_2node_mooncake.sh      # 在 217 上
#   可显式指定角色：NODE_INDEX=1 LOCAL_IP=192.168.25.217 ...
#
# 常用可覆盖项：
#   MODEL=/path/to/model  DEVICES=0,1,2,3  PORT=8001  MASTER_PORT=50052
#   TP_SIZE=4  DP_SIZE=4  MEM_FRACTION=0.72  STORE_PROTOCOL=tcp|ascend  GLOBAL_SEG=8gb
#   CONFIG_PREFIX=dsv4_tp4_p128   CHUNKED=65536   SGLANG_EXTRA_ARGS="..."
#
# 起完验证（在任一台跑，见随附的 l3_cross_check.py）：
#   python3 l3_cross_check.py --a http://$NODE0_IP:8001 --b http://<node1_ip>:8001 \
#                             --tokens 3000 5000 8000
#
# 注意：本脚本**不**传 --disable-radix-cache —— HiCache 的 L1/L2/L3 依赖 radix cache。
# =============================================================================
set -eo pipefail

DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
LOG="${LOG_DIR:-$DIR/logs}"
mkdir -p "$LOG"

# ---------------------------------------------------------------- 双机必填/自动
NODE0_IP=${NODE0_IP:-}
[ -n "$NODE0_IP" ] || { echo "ERROR: 必须指定 node0 的 IP，例如 NODE0_IP=192.168.25.216 $0" >&2; exit 1; }

LOCAL_IP=${LOCAL_IP:-$(hostname -I 2>/dev/null | tr ' ' '\n' | grep -v '^$' | grep -v '^127\.' | head -1)}
[ -n "$LOCAL_IP" ] || { echo "ERROR: 取不到本机 IP，请显式 LOCAL_IP=x.x.x.x" >&2; exit 1; }

if [ -n "${NODE_INDEX:-}" ]; then
  NODE_INDEX=$NODE_INDEX
elif [ "$LOCAL_IP" = "$NODE0_IP" ]; then
  NODE_INDEX=0
else
  NODE_INDEX=1
fi

MODEL=${MODEL:-/mnt/share/weight/DeepSeek-V4-Flash}
[ -d "$MODEL" ] || { echo "ERROR: 模型目录不存在: ${MODEL}（用 MODEL=/path 指定）" >&2; exit 1; }
HOST=${HOST:-$LOCAL_IP}                 # ★ 与单机版不同：绑定本机 IP
PORT=${PORT:-8001}                      # 两台可同端口（IP 不同）
MASTER_PORT=${MASTER_PORT:-50052}
MASTER_METRICS_PORT=${MASTER_METRICS_PORT:-9004}
DEVICES=${ASCEND_RT_VISIBLE_DEVICES:-0,1,2,3}
MF_PROTOCOL=${MF_PROTOCOL:-device_urma}
TP_SIZE=${TP_SIZE:-4}
DP_SIZE=${DP_SIZE:-4}
PAGE_SIZE=${PAGE_SIZE:-128}
MEM_FRACTION=${MEM_FRACTION:-0.72}
MAX_RUNNING=${MAX_RUNNING:-64}
CHUNKED=${CHUNKED:-65536}
MAX_PREFILL=${MAX_PREFILL:-65536}
STORE_PROTOCOL=${STORE_PROTOCOL:-tcp}
GLOBAL_SEG=${GLOBAL_SEG:-8gb}
SGL_ROOT=${SGL_ROOT:-/mnt/share/gjs/hicache/new/sglang}
SGLANG_EXTRA_ARGS=${SGLANG_EXTRA_ARGS:-}
# ★ 两台必须一致：keys 里除了页 hash 只有这一个前缀，用来隔离不同模型/配置的空间
CONFIG_PREFIX=${CONFIG_PREFIX:-dsv4_tp${TP_SIZE}dp${DP_SIZE}_p${PAGE_SIZE}}

HICACHE_SIZE=${HICACHE_SIZE:-}
if [ -n "$HICACHE_SIZE" ]; then
  HICACHE_ARGS=(--hicache-size "$HICACHE_SIZE")
else
  HICACHE_ARGS=(--hicache-ratio "${HICACHE_RATIO:-0.5}")
fi

echo "==> role=node${NODE_INDEX} local_ip=$LOCAL_IP node0=$NODE0_IP config_prefix=$CONFIG_PREFIX"

echo performance | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor >/dev/null 2>&1 || true
sysctl -w vm.swappiness=0 >/dev/null 2>&1 || true
sysctl -w kernel.numa_balancing=0 >/dev/null 2>&1 || true

# ---- TENT 配置（内嵌；每台各一份，元数据/自通告地址指向真实 IP） ----
TENT_CONF="$DIR/tent_memfabric_dsv4_node${NODE_INDEX}.json"
if [ ! -f "$TENT_CONF" ]; then
  cat > "$TENT_CONF" <<JSON
{
    "local_segment_name": "${TENT_LOCAL_SEGMENT_NAME:-dsv4-node${NODE_INDEX}}",
    "metadata_type": "p2p",
    "metadata_servers": "${TENT_METADATA_SERVERS:-$NODE0_IP:2379}",
    "rpc_server_hostname": "${TENT_RPC_HOST:-$LOCAL_IP}",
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
  echo "==> 已生成 ${TENT_CONF} (metadata=${NODE0_IP}:2379, rpc=${LOCAL_IP})"
fi

# ---- CANN + MemFabric 运行时环境 ----
for c in /usr/local/Ascend/ascend-toolkit/latest/opp/vendors/customize/bin/set_env.bash \
         /usr/local/Ascend/ascend-toolkit/latest/opp/vendors/custom_transformer/bin/set_env.bash \
         /usr/local/Ascend/ascend-toolkit/latest/set_env.sh \
         /usr/local/Ascend/nnal/atb/set_env.sh; do
  if [ -f "$c" ]; then
    # shellcheck disable=SC1090
    source "$c" >/dev/null 2>&1 || true
  fi
done

MF_LIB="$(python3 -c 'import memfabric_hybrid, os; print(os.path.join(os.path.dirname(memfabric_hybrid.__file__), "lib"))' 2>/dev/null | tail -1 || true)"
[ -n "$MF_LIB" ] || { echo "ERROR: 未安装 memfabric_hybrid（需含 batch API 的版本）" >&2; exit 1; }
export LD_LIBRARY_PATH="$MF_LIB:$LD_LIBRARY_PATH"
export MC_USE_TENT=1
export MC_TENT_CONF="$TENT_CONF"
export MF_PROTOCOL
export MF_HYBM_URMA_SWAP_SPACE_SIZE=${MF_HYBM_URMA_SWAP_SPACE_SIZE:-512}
export MF_HYBM_RDMA_SWAP_SPACE_SIZE=${MF_HYBM_RDMA_SWAP_SPACE_SIZE:-512}
export ASCEND_RT_VISIBLE_DEVICES=$DEVICES
export PYTHONPATH="$SGL_ROOT/python:${PYTHONPATH:-}"
export PYTORCH_NPU_ALLOC_CONF="expandable_segments:True"
export STREAMS_PER_DEVICE=32
export SGLANG_SET_CPU_AFFINITY=1
export PYTHONUNBUFFERED=1
export ASCEND_USE_FIA=1
export SGLANG_HICACHE_MOONCAKE_REUSE_TE=0

# HCCL：每个服务都是单机 tp4dp4，用 lo 即可；若改成跨机 TP 再换成业务网卡
export HCCL_BUFFSIZE=${HCCL_BUFFSIZE:-2048}
export HCCL_SOCKET_IFNAME=${HCCL_SOCKET_IFNAME:-lo}
export GLOO_SOCKET_IFNAME=${GLOO_SOCKET_IFNAME:-lo}
export HCCL_INTRA_DMA_ENABLE=1

# dsv4 专用开关
export SGLANG_OPT_USE_OVERLAP_STORE_CACHE=False
export FORCE_DRAFT_MODEL_NON_QUANT=1
export SGLANG_DSV4_FP4_EXPERTS=True
export SGLANG_OPT_FUSE_WQA_WKV=0
export SGLANG_OPT_BF16_FP32_GEMM_ALGO=torch
export SGLANG_OPT_USE_FUSED_HASH_TOPK=False
export SGLANG_OPT_USE_TILELANG_MHC_PRE=False
export SGLANG_OPT_DEEPGEMM_HC_PRENORM=False
export SGLANG_OPT_USE_TILELANG_MHC_POST=False
export SGLANG_OPT_FP8_WO_A_GEMM=False

# spec / 性能
export SGLANG_ENABLE_SPEC_V2=1
export SGLANG_ENABLE_OVERLAP_PLAN_STREAM=1
export SGLANG_SCHEDULER_DECREASE_PREFILL_IDLE=1
export SGLANG_PREFILL_DELAYER_MAX_DELAY_PASSES=100
export SGLANG_ENABLE_WAR_BARRIER=1
export SGLANG_FORCE_COARSE_WAR_BARRIER=1

echo "==> MF_PROTOCOL=$MF_PROTOCOL  store_protocol=$STORE_PROTOCOL  devices=$DEVICES  tp=$TP_SIZE  dp=$DP_SIZE"
echo "==> chunked=$CHUNKED  page_size=$PAGE_SIZE  mem_fraction=$MEM_FRACTION  max_prefill=$MAX_PREFILL"
echo "==> master=$NODE0_IP:$MASTER_PORT  server=$HOST:$PORT  model=$MODEL"
[ -n "$SGLANG_EXTRA_ARGS" ] && echo "==> SGLANG_EXTRA_ARGS=$SGLANG_EXTRA_ARGS"

# ---- 1. mooncake master：只在 node0 起；node1 等它就绪 ----
port_in_use() {
  python3 - "$1" "$2" <<"PY"
import socket, sys
s = socket.socket(); s.settimeout(0.8)
try:
    s.connect((sys.argv[1], int(sys.argv[2]))); print("up"); sys.exit(0)
except OSError:
    sys.exit(1)
PY
}
if [ "$NODE_INDEX" = "0" ]; then
  if port_in_use 127.0.0.1 "$MASTER_PORT" >/dev/null; then
    echo "==> mooncake master 已在端口 $MASTER_PORT 运行，复用"
  else
    nohup mooncake_master --rpc_port "$MASTER_PORT" --metrics_port "$MASTER_METRICS_PORT" \
        --eviction_high_watermark_ratio=0.95 > "$LOG/master.log" 2>&1 &
    echo "==> mooncake master pid=$! (rpc $MASTER_PORT, metrics $MASTER_METRICS_PORT)"
    sleep 5
  fi
else
  echo "==> 等待 node0 master $NODE0_IP:$MASTER_PORT ..."
  for t in $(seq 1 120); do
    if port_in_use "$NODE0_IP" "$MASTER_PORT" >/dev/null; then
      echo "==> node0 master 可达（等待 ${t}s）"
      break
    fi
    [ "$t" = "120" ] && { echo "ERROR: 连不上 $NODE0_IP:$MASTER_PORT（先在 node0 起服务，并检查防火墙）" >&2; exit 1; }
    sleep 1
  done
fi

# ---- 2. SGLang server（Mooncake L3 + MemFabric transport，共享同一个 master） ----
L3_CONF="{\"master_server_address\":\"${NODE0_IP}:${MASTER_PORT}\",\"metadata_server\":\"P2PHANDSHAKE\",\"protocol\":\"${STORE_PROTOCOL}\",\"global_segment_size\":\"${GLOBAL_SEG}\",\"local_hostname\":\"${LOCAL_IP}\",\"config_prefix\":\"${CONFIG_PREFIX}\"}"

# shellcheck disable=SC2086
nohup python3 -m sglang.launch_server \
  --model-path "$MODEL" \
  --attention-backend dsv4 \
  --device npu \
  --tp-size "$TP_SIZE" \
  --dp-size "$DP_SIZE" \
  --enable-dp-attention \
  --enable-dp-lm-head \
  --page-size "$PAGE_SIZE" \
  --trust-remote-code \
  --watchdog-timeout 9000 \
  --host "$HOST" \
  --port "$PORT" \
  --mem-fraction-static "$MEM_FRACTION" \
  --max-running-requests "$MAX_RUNNING" \
  --chunked-prefill-size "$CHUNKED" \
  --max-prefill-tokens "$MAX_PREFILL" \
  --cuda-graph-bs-decode 1 2 4 8 10 16 \
  --kv-cache-dtype auto \
  --reasoning-parser deepseek-v4 \
  --enable-hierarchical-cache \
  --hicache-io-backend kernel_ascend \
  --enable-cache-report \
  --hicache-storage-prefetch-policy "${HICACHE_PREFETCH_POLICY:-wait_complete}" \
  --hicache-write-policy "${HICACHE_WRITE_POLICY:-write_through}" \
  "${HICACHE_ARGS[@]}" $SGLANG_EXTRA_ARGS \
  --hicache-storage-backend mooncake \
  --hicache-storage-backend-extra-config "$L3_CONF" \
  > "$LOG/server_node${NODE_INDEX}.log" 2>&1 &
echo "==> sglang pid=$!  node=${NODE_INDEX}  port=$PORT  log=$LOG/server_node${NODE_INDEX}.log"
echo "==> 等待就绪（3-10 分钟）: curl -s http://$HOST:$PORT/ready"
echo "==> 两台都 ready 后验证跨机复用："
echo "    python3 $DIR/l3_cross_check.py --a http://$NODE0_IP:$PORT --b http://<node1_ip>:$PORT --tokens 3000 5000 8000"


```