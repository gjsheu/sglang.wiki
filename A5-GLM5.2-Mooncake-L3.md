```shell

#!/usr/bin/env bash
# =============================================================================
# 启动脚本：GLM-5.2 双机 + Mooncake L3 backend + MemFabric transport
#
# 前置：
#   - mooncake 已安装（构建时 USE_TENT=ON + USE_MEMFABRIC=ON）
#   - memfabric_hybrid 已安装（需含 batch API：smem_trans_batch_copy 等）
#   - NPU 容器内运行，CANN set_env.sh 可用
#
# 同一脚本跑在两台上，按本机 IP 自动判定 node_rank 并补齐多机参数。
#   node 0: 141.61.41.195   <- 同时负责 mooncake master 与 dist-init
#   node 1: 141.61.41.196
#
# 用法（每台容器内，先 node0 再 node1）：
#   bash launch_glm_mooncake_memfabric_2node.sh
#   常用可覆盖项：
#     MODEL=/path/to/model  DEVICES=0,1,2,3,4,5,6,7  PORT=30000  MASTER_PORT=50052
#     TP_SIZE=16  MEM_FRACTION=0.9  STORE_PROTOCOL=tcp|ascend  GLOBAL_SEG=8gb
#     HCCL_IFNAME=enp34s0f1  GLOO_IFNAME=data0.3001
#     SGLANG_EXTRA_ARGS="--disable-cuda-graph"     # A5 上 graph capture 崩时加
#
# 注意：NODE_IP 数组顺序 = node_rank 顺序，第 0 个就是 master/dist-init 主机，
#       两台机器上必须完全一致。
# =============================================================================
set -eo pipefail

{ echo performance | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor >/dev/null 2>&1; } || true
{ sysctl -w vm.swappiness=0 >/dev/null 2>&1; } || true
{ sysctl -w kernel.numa_balancing=0 >/dev/null 2>&1; } || true
{ sysctl -w kernel.sched_migration_cost_ns=50000 >/dev/null 2>&1; } || true

export SGLANG_SET_CPU_AFFINITY=1
unset https_proxy http_proxy HTTPS_PROXY HTTP_PROXY ASCEND_LAUNCH_BLOCKING

# ---- 参数 ----
NODE_IP=('141.61.41.195' '141.61.41.196')
MODEL=${MODEL:-/mnt/share/w00936111/GLM-5.2-W4A8C8-A5-0731}
# MODEL=/mnt/share/w00936111/GLM-5.2-W8A8C8-mxfp8
PORT=${PORT:-30000}
MASTER_PORT=${MASTER_PORT:-50052}
MASTER_METRICS_PORT=${MASTER_METRICS_PORT:-9004}
DIST_INIT_PORT=${DIST_INIT_PORT:-5000}
DEVICES=${ASCEND_RT_VISIBLE_DEVICES:-0,1,2,3,4,5,6,7}
TP_SIZE=${TP_SIZE:-16}
MEM_FRACTION=${MEM_FRACTION:-0.90}
STORE_PROTOCOL=${STORE_PROTOCOL:-tcp}          # tcp=堆内存；ascend=aclrtMallocHost
GLOBAL_SEG=${GLOBAL_SEG:-8gb}
MF_PROTOCOL=${MF_PROTOCOL:-device_urma}
HCCL_IFNAME=${HCCL_IFNAME:-enp34s0f1}
GLOO_IFNAME=${GLOO_IFNAME:-data0.3001}
SGLANG_EXTRA_ARGS=${SGLANG_EXTRA_ARGS:-}
LOG=${LOG_DIR:-/mnt/share/gjs/hicache/glm/logs/a5_mooncake_2node}
mkdir -p "$LOG"

[ -d "$MODEL" ] || { echo "ERROR: 模型目录不存在: $MODEL（用 MODEL=/path 指定）" >&2; exit 1; }

HICACHE_SIZE=${HICACHE_SIZE:-}
if [ -n "$HICACHE_SIZE" ]; then
  HICACHE_ARGS=(--hicache-size "$HICACHE_SIZE")
else
  HICACHE_ARGS=(--hicache-ratio 0.5)
fi

# ---- CANN + 框架 ----
CANV=""
for c in /usr/local/Ascend/cann-9.1.0/set_env.sh /usr/local/Ascend/ascend-toolkit/latest/set_env.sh; do
  [ -f "$c" ] && CANV="$c" && break
done
[ -n "$CANV" ] || { echo "ERROR: 找不到 CANN set_env.sh" >&2; exit 1; }
# shellcheck disable=SC1090
source "$CANV"
if [ -f /usr/local/Ascend/nnal/atb/set_env.sh ]; then source /usr/local/Ascend/nnal/atb/set_env.sh; fi

MF_LIB="$(python3 -c 'import memfabric_hybrid, os; print(os.path.join(os.path.dirname(memfabric_hybrid.__file__), "lib"))' 2>/dev/null || true)"
[ -n "$MF_LIB" ] || { echo "ERROR: 未安装 memfabric_hybrid（需含 batch API 的版本）" >&2; exit 1; }
export LD_LIBRARY_PATH="$MF_LIB:$LD_LIBRARY_PATH"
export SGL_ROOT=${SGL_ROOT:-/mnt/share/gjs/hicache/new/sglang}
export PYTHONPATH="$SGL_ROOT/python:${PYTHONPATH:-}"
export PYTHONUNBUFFERED=1
export PYTHONDONTWRITEBYTECODE=1
export ASCEND_RT_VISIBLE_DEVICES="$DEVICES"
export PYTORCH_NPU_ALLOC_CONF="expandable_segments:True"
export STREAMS_PER_DEVICE=32
export ASCEND_USE_FIA=1
export HCCL_OP_EXPANSION_MODE=AIV
export HCCL_CONNECT_TIMEOUT=300
export HCCL_EXEC_TIMEOUT=68
export ACL_DEVICE_SYNC_TIMEOUT=60
export SGLANG_ENABLE_SPEC_V2=1
export SGLANG_ENABLE_OVERLAP_PLAN_STREAM=1
export SGLANG_HICACHE_MOONCAKE_REUSE_TE=0
export MF_HYBM_URMA_SWAP_SPACE_SIZE=512
export MF_HYBM_RDMA_SWAP_SPACE_SIZE=512
export MF_PROTOCOL
unset HCCL_IF_IP HCCL_SOCKET_FAMILY RANK_TABLE_FILE 2>/dev/null || true

port_in_use() {   # port_in_use <host> <port>
  python3 - "$1" "$2" <<"PY"
import socket, sys
s = socket.socket()
s.settimeout(0.5)
try:
    s.connect((sys.argv[1], int(sys.argv[2])))
    print("up"); sys.exit(0)
except OSError:
    sys.exit(1)
PY
}

LOCAL_HOST1=$(hostname -I | awk '{print $1}')
LOCAL_HOST2=$(hostname -I | awk '{print $2}')

for i in "${!NODE_IP[@]}"; do
  if [[ "$LOCAL_HOST1" == "${NODE_IP[$i]}" || "$LOCAL_HOST2" == "${NODE_IP[$i]}" ]]; then
    echo "role=mixed node=${NODE_IP[$i]} node_rank=$i"

    export HCCL_SOCKET_IFNAME=$HCCL_IFNAME
    export GLOO_SOCKET_IFNAME=$GLOO_IFNAME

    # ---- TENT 配置（每台一份，rpc_server_hostname 用本机 IP）----
    TENT_CONF="$LOG/tent_$i.json"
    cat > "$TENT_CONF" <<JSON
{
    "local_segment_name": "",
    "metadata_type": "p2p",
    "metadata_servers": "${NODE_IP[0]}:2379",
    "rpc_server_hostname": "${NODE_IP[$i]}",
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
    export MC_USE_TENT=1
    export MC_TENT_CONF="$TENT_CONF"

    L3_CONFIG="{\"master_server_address\":\"${NODE_IP[0]}:${MASTER_PORT}\",\"metadata_server\":\"P2PHANDSHAKE\",\"protocol\":\"${STORE_PROTOCOL}\",\"global_segment_size\":\"${GLOBAL_SEG}\",\"local_hostname\":\"${NODE_IP[$i]}\"}"

    echo "==> MF_PROTOCOL=$MF_PROTOCOL  store_protocol=$STORE_PROTOCOL  devices=$DEVICES  tp=$TP_SIZE(nodes=2)"
    echo "==> master=${NODE_IP[0]}:$MASTER_PORT  dist-init=${NODE_IP[0]}:$DIST_INIT_PORT  server=${NODE_IP[$i]}:$PORT"
    [ -n "$SGLANG_EXTRA_ARGS" ] && echo "==> SGLANG_EXTRA_ARGS=$SGLANG_EXTRA_ARGS"

    # ---- 1. mooncake master（仅 node0）----
    if [[ $i -eq 0 ]]; then
      if port_in_use 127.0.0.1 "$MASTER_PORT"; then
        echo "==> mooncake master 已在端口 $MASTER_PORT 运行，复用"
      else
        nohup mooncake_master -rpc_port "$MASTER_PORT" --metrics_port "$MASTER_METRICS_PORT" \
            --eviction_high_watermark_ratio=0.95 > "$LOG/master.log" 2>&1 &
        echo "$!" > "$LOG/master.pid"
        echo "==> mooncake master pid=$! (rpc $MASTER_PORT, metrics $MASTER_METRICS_PORT) log=$LOG/master.log"
        sleep 5
      fi
    else
      # node1 等 node0 的 master 起来（最多 60s）
      for t in $(seq 1 60); do
        port_in_use "${NODE_IP[0]}" "$MASTER_PORT" >/dev/null && break
        if [ "$t" -eq 60 ]; then
          echo "ERROR: 连不上 ${NODE_IP[0]}:${MASTER_PORT}，先起 node0" >&2
          exit 1
        fi
        sleep 1
      done
      echo "==> node0 master ${NODE_IP[0]}:$MASTER_PORT 已可连"
    fi

    # ---- 2. SGLang server（Mooncake L3 + MemFabric transport）----
    # shellcheck disable=SC2086
    nohup python3 -m sglang.launch_server \
      --model-path "$MODEL" \
      --served-model-name GLM-NEXT \
      --device npu --attention-backend ascend \
      --tp-size "$TP_SIZE" --nnodes 2 --node-rank "$i" --dist-init-addr "${NODE_IP[0]}:${DIST_INIT_PORT}" \
      --trust-remote-code --quantization modelslim \
      --page-size 128 --chunked-prefill-size 128 --max-prefill-tokens 131072 \
      --mem-fraction-static "$MEM_FRACTION" --max-running-requests 16 \
      --cuda-graph-bs-decode 16 --load-balance-method round_robin \
      --enable-multimodal \
      --speculative-algorithm NEXTN --speculative-draft-model-path "$MODEL" \
      --speculative-num-steps 3 --speculative-eagle-topk 1 --speculative-num-draft-tokens 4 \
      --watchdog-timeout 9000 \
      --host "${NODE_IP[$i]}" --port "$PORT" \
      --enable-hierarchical-cache --hicache-io-backend kernel_ascend \
      --enable-cache-report --enable-metrics \
      --hicache-write-policy write_through \
      --hicache-storage-prefetch-policy "${HICACHE_PREFETCH_POLICY:-wait_complete}" \
      "${HICACHE_ARGS[@]}" $SGLANG_EXTRA_ARGS \
      --hicache-storage-backend mooncake \
      --hicache-storage-backend-extra-config "$L3_CONFIG" \
      > "$LOG/server_$i.log" 2>&1 &

    echo "==> sglang pid=$!  port=$PORT  log=$LOG/server_$i.log"
    echo "==> health: curl -s http://${NODE_IP[0]}:$PORT/health"
    echo "==> 停服务: pkill -f sglang.launch_server ; kill \$(cat $LOG/master.pid 2>/dev/null)"
    break
  fi
done


```