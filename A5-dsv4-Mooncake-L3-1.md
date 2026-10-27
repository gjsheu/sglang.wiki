```shell

#!/usr/bin/env bash
# =============================================================================
# 启动脚本：DeepSeek-V4 (dsv4 backend) + Mooncake L3 + MemFabric/TENT transport（A5）
#
# 由两份已验证配置合成：
#   * DSV4 引擎参数 ← 你们的 dsv4 启动脚本（tp4 + dp4 + dp-attention + dp-lm-head,
#     --attention-backend dsv4, page-size 128, mem-fraction 0.72, SGLANG_OPT_* / WAR
#     barrier / prefill-delayer 等环境）
#   * L3 链路 ← 已在 A5 跑通的 GLM mooncake L3 脚本（mooncake master + MemFabric TENT
#     device_urma + write_through + wait_complete + SGLANG_HICACHE_MOONCAKE_REUSE_TE=0）
#
# 用法：
#   ./launch_dsv4_a5_mooncake.sh              # 默认：4 卡，L3 开
#   DRY_RUN=1 ./launch_dsv4_a5_mooncake.sh    # 只打印最终命令，不启动
#   L3=0 ./launch_dsv4_a5_mooncake.sh         # 只跑 L1/L2（基线）
#   CHUNKED=128 ./launch_dsv4_a5_mooncake.sh  # 想让 cold 与命中位一致时用（见文件末尾）
#
# 关键点：原 dsv4 脚本里的 --disable-radix-cache 必须去掉，否则 HiCache 不工作。
#
# 可覆盖：MODEL HOST PORT MASTER_PORT MASTER_METRICS_PORT DEVICES TP_SIZE DP_SIZE
#         MEM_FRACTION MAX_RUNNING CHUNKED MAX_PREFILL CG_BS PAGE_SIZE
#         HICACHE_RATIO/HICACHE_SIZE HICACHE_LAYOUT HICACHE_WRITE_POLICY
#         HICACHE_PREFETCH_POLICY STORE_PROTOCOL GLOBAL_SEG MF_PROTOCOL
#         SGL_ROOT ENABLE_MTP SGLANG_EXTRA_ARGS
# =============================================================================
set -uo pipefail

DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
LOG="${LOG_DIR:-$DIR/logs}"
mkdir -p "$LOG"

# ---------------- 模型 / 拓扑 ----------------
MODEL=${MODEL:-/mnt/share/weight/DeepSeek-V4-Flash}
HOST=${HOST:-0.0.0.0}
PORT=${PORT:-8001}
MASTER_PORT=${MASTER_PORT:-50052}
MASTER_METRICS_PORT=${MASTER_METRICS_PORT:-9004}
DEVICES=${ASCEND_RT_VISIBLE_DEVICES:-0,1,2,3}   # tp4 + dp4 = 4 卡
TP_SIZE=${TP_SIZE:-4}
DP_SIZE=${DP_SIZE:-4}
PAGE_SIZE=${PAGE_SIZE:-128}
MEM_FRACTION=${MEM_FRACTION:-0.72}
MAX_RUNNING=${MAX_RUNNING:-64}
CHUNKED=${CHUNKED:-65536}
MAX_PREFILL=${MAX_PREFILL:-65536}
CG_BS=${CG_BS:-"1 2 4 8 10 16"}

# ---------------- L3 ----------------
L3=${L3:-1}
MF_PROTOCOL=${MF_PROTOCOL:-device_urma}
STORE_PROTOCOL=${STORE_PROTOCOL:-tcp}        # tcp=堆内存；ascend=aclrtMallocHost
GLOBAL_SEG=${GLOBAL_SEG:-8gb}
HICACHE_PREFETCH_POLICY=${HICACHE_PREFETCH_POLICY:-wait_complete}
HICACHE_WRITE_POLICY=${HICACHE_WRITE_POLICY:-write_through}
HICACHE_LAYOUT=${HICACHE_LAYOUT:-}           # 留空=用树里的默认；L3 恢复不出页时再试显式指定
SGL_ROOT=${SGL_ROOT:-/mnt/share/gjs/hicache/new/sglang}
ENABLE_MTP=${ENABLE_MTP:-0}                  # DSPARK draft（原脚本里是注释状态，未验证）
SGLANG_EXTRA_ARGS=${SGLANG_EXTRA_ARGS:-}
DRY_RUN=${DRY_RUN:-0}

if [ -n "${HICACHE_SIZE:-}" ]; then
  HICACHE_ARGS=(--hicache-size "$HICACHE_SIZE")
else
  HICACHE_ARGS=(--hicache-ratio "${HICACHE_RATIO:-0.5}")
fi

if [ "${DRY_RUN:-0}" != "1" ]; then
  [ -d "$MODEL" ] || { echo "ERROR: 模型目录不存在: ${MODEL}" >&2; exit 1; }
  [ -d "$SGL_ROOT/python/sglang/srt" ] || { echo "ERROR: SGL_ROOT 不是 sglang 仓库: ${SGL_ROOT}" >&2; exit 1; }
fi

echo "==> model=$MODEL  devices=$DEVICES  tp=$TP_SIZE dp=$DP_SIZE  port=$PORT  l3=$L3"
echo "==> mem_fraction=$MEM_FRACTION  chunked=$CHUNKED  max_prefill=$MAX_PREFILL  page=$PAGE_SIZE"
[ "$L3" = "1" ] && echo "==> L3: mooncake @127.0.0.1:$MASTER_PORT  mf=$MF_PROTOCOL  store=$STORE_PROTOCOL  seg=$GLOBAL_SEG"
[ "$CHUNKED" != "$PAGE_SIZE" ] && echo "==> 提示：CHUNKED($CHUNKED) != page_size($PAGE_SIZE)，cold 与命中不会位一致；要内容对比用 CHUNKED=128"

# ---------------- 基础环境（照抄 dsv4 脚本） ----------------
echo performance | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor >/dev/null 2>&1 || true
sysctl -w vm.swappiness=0 >/dev/null 2>&1 || true
sysctl -w kernel.numa_balancing=0 >/dev/null 2>&1 || true

for c in /usr/local/Ascend/ascend-toolkit/latest/opp/vendors/customize/bin/set_env.bash \
         /usr/local/Ascend/ascend-toolkit/latest/opp/vendors/custom_transformer/bin/set_env.bash \
         /usr/local/Ascend/cann-9.1.0/set_env.sh \
         /usr/local/Ascend/ascend-toolkit/latest/set_env.sh \
         /usr/local/Ascend/nnal/atb/set_env.sh; do
  # shellcheck disable=SC1090
  [ -f "$c" ] && source "$c" 2>/dev/null || true
done

export PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
export STREAMS_PER_DEVICE=32
export SGLANG_SET_CPU_AFFINITY=1

# HCCL
export HCCL_BUFFSIZE=${HCCL_BUFFSIZE:-2048}
export HCCL_SOCKET_IFNAME=${HCCL_SOCKET_IFNAME:-lo}
export GLOO_SOCKET_IFNAME=${GLOO_SOCKET_IFNAME:-lo}
export HCCL_INTRA_DMA_ENABLE=1

# dsv4 专用开关（照抄，勿随意改）
export SGLANG_OPT_USE_OVERLAP_STORE_CACHE=${SGLANG_OPT_USE_OVERLAP_STORE_CACHE:-False}
export FORCE_DRAFT_MODEL_NON_QUANT=1
export SGLANG_DSV4_FP4_EXPERTS=${SGLANG_DSV4_FP4_EXPERTS:-True}
export SGLANG_OPT_FUSE_WQA_WKV=0
export SGLANG_OPT_BF16_FP32_GEMM_ALGO=torch
export SGLANG_OPT_USE_FUSED_HASH_TOPK=False
export SGLANG_OPT_USE_TILELANG_MHC_PRE=False
export SGLANG_OPT_DEEPGEMM_HC_PRENORM=False
export SGLANG_OPT_USE_TILELANG_MHC_POST=False
export SGLANG_OPT_FP8_WO_A_GEMM=False

# spec / 性能
export SGLANG_ENABLE_SPEC_V2=${SGLANG_ENABLE_SPEC_V2:-1}
export SGLANG_ENABLE_OVERLAP_PLAN_STREAM=1
export SGLANG_SCHEDULER_DECREASE_PREFILL_IDLE=1
export SGLANG_PREFILL_DELAYER_MAX_DELAY_PASSES=100
export SGLANG_ENABLE_WAR_BARRIER=1
export SGLANG_FORCE_COARSE_WAR_BARRIER=1

export PYTHONUNBUFFERED=1
export ASCEND_RT_VISIBLE_DEVICES=$DEVICES
export PYTHONPATH="$SGL_ROOT/python:${PYTHONPATH:-}"

# ---------------- L3 运行时（MemFabric TENT） ----------------
L3_ARGS=()
if [ "$L3" = "1" ]; then
  TENT_CONF="$DIR/tent_memfabric_dsv4.json"
  if [ ! -f "$TENT_CONF" ]; then
    cat > "$TENT_CONF" <<JSON
{
    "local_segment_name": "",
    "metadata_type": "p2p",
    "metadata_servers": "${TENT_METADATA:-127.0.0.1:2379}",
    "rpc_server_hostname": "${TENT_RPC_HOST:-127.0.0.1}",
    "rpc_server_port": 0,
    "log_level": "info",
    "transports": { "memfabric": { "enable": true } },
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
  MF_LIB="$(python3 -c 'import memfabric_hybrid, os; print(os.path.join(os.path.dirname(memfabric_hybrid.__file__), "lib"))' 2>/dev/null | tail -1 || true)"
  if [ -n "$MF_LIB" ]; then
    export LD_LIBRARY_PATH="$MF_LIB:${LD_LIBRARY_PATH:-}"
  elif [ "$DRY_RUN" = "1" ]; then
    echo "==> [dry-run] 未找到 memfabric_hybrid，真实启动会失败"
  else
    echo "ERROR: 未安装 memfabric_hybrid（需含 batch API）" >&2; exit 1
  fi
  export MC_USE_TENT=1
  export MC_TENT_CONF="$TENT_CONF"
  export MF_PROTOCOL
  # 必须关：复用 device communicator 里的 TE 会导致 ACL context 不一致
  export SGLANG_HICACHE_MOONCAKE_REUSE_TE=0
  export MF_HYBM_URMA_SWAP_SPACE_SIZE=${MF_HYBM_URMA_SWAP_SPACE_SIZE:-512}
  export MF_HYBM_RDMA_SWAP_SPACE_SIZE=${MF_HYBM_RDMA_SWAP_SPACE_SIZE:-512}

  L3_ARGS=(
    --enable-hierarchical-cache
    --hicache-io-backend kernel_ascend
    --enable-cache-report
    --hicache-storage-backend mooncake
    --hicache-storage-prefetch-policy "$HICACHE_PREFETCH_POLICY"
    --hicache-write-policy "$HICACHE_WRITE_POLICY"
    "${HICACHE_ARGS[@]}"
    --hicache-storage-backend-extra-config "{\"master_server_address\":\"127.0.0.1:${MASTER_PORT}\",\"metadata_server\":\"P2PHANDSHAKE\",\"protocol\":\"${STORE_PROTOCOL}\",\"global_segment_size\":\"${GLOBAL_SEG}\",\"local_hostname\":\"127.0.0.1\"}"
  )
  [ -n "$HICACHE_LAYOUT" ] && L3_ARGS+=(--hicache-mem-layout "$HICACHE_LAYOUT")
fi

SPEC_ARGS=()
if [ "$ENABLE_MTP" = "1" ]; then
  SPEC_ARGS=(--speculative-algorithm DSPARK
             --speculative-draft-model-path "$MODEL"
             --speculative-draft-model-quantization modelslim
             --speculative-draft-attention-backend ascend
             --speculative-num-draft-tokens 6
             --speculative-dspark-block-size 5)
fi

# ---------------- 1. mooncake master（L3 时） ----------------
port_in_use() {
  python3 - "$1" <<"PY"
import socket, sys
s = socket.socket(); s.settimeout(0.5)
try:
    s.connect(("127.0.0.1", int(sys.argv[1]))); print("up"); sys.exit(0)
except OSError:
    sys.exit(1)
PY
}
if [ "$L3" = "1" ]; then
  if port_in_use "$MASTER_PORT" >/dev/null 2>&1; then
    echo "==> mooncake master 已在端口 $MASTER_PORT 运行，复用"
  elif [ "$DRY_RUN" = "1" ]; then
    echo "==> [dry-run] 将启动 mooncake_master --rpc_port $MASTER_PORT --metrics_port $MASTER_METRICS_PORT"
  else
    nohup mooncake_master --rpc_port "$MASTER_PORT" --metrics_port "$MASTER_METRICS_PORT" \
        --eviction_high_watermark_ratio=0.95 > "$LOG/master.log" 2>&1 &
    echo "==> mooncake master pid=$! (rpc $MASTER_PORT, metrics $MASTER_METRICS_PORT)"
    sleep 5
  fi
fi

# ---------------- 2. SGLang ----------------
# 注意：这里**没有** --disable-radix-cache（HiCache 依赖 radix cache）。
# shellcheck disable=SC2086
CMD=(python3 -m sglang.launch_server
  --model-path "$MODEL"
  --attention-backend dsv4
  --device npu
  --tp-size "$TP_SIZE"
  --dp-size "$DP_SIZE"
  --enable-dp-attention
  --enable-dp-lm-head
  --page-size "$PAGE_SIZE"
  --trust-remote-code
  --watchdog-timeout 9000
  --host "$HOST" --port "$PORT"
  --mem-fraction-static "$MEM_FRACTION"
  --max-running-requests "$MAX_RUNNING"
  --chunked-prefill-size "$CHUNKED"
  --max-prefill-tokens "$MAX_PREFILL"
  --cuda-graph-bs-decode $CG_BS
  --kv-cache-dtype "${KV_CACHE_DTYPE:-auto}"
  --reasoning-parser deepseek-v4
  ${L3_ARGS[@]+"${L3_ARGS[@]}"}
  ${SPEC_ARGS[@]+"${SPEC_ARGS[@]}"}
  $SGLANG_EXTRA_ARGS)

if [ "$DRY_RUN" = "1" ]; then
  echo "----- 将执行 -----"
  echo "${CMD[*]}"
  echo "------------------"
  exit 0
fi

nohup "${CMD[@]}" > "$LOG/server.log" 2>&1 &
echo "==> sglang pid=$!  port=$PORT  log=$LOG/server.log"
echo "==> 等待就绪（DSV4 权重较大，通常 3-10 分钟）: curl -s http://127.0.0.1:$PORT/ready"

# =============================================================================
# 和你们原 dsv4 脚本的差异（只列会影响行为的）：
#   1. 去掉 --disable-radix-cache：HiCache 的 L1/L2/L3 全靠 radix cache，
#      带上它 --enable-hierarchical-cache 等于没开。要纯基线性能对比再用 L3=0 并手加回去。
#   2. 增加 L3 一整套（mooncake + TENT/URMA），以及 --enable-cache-report 便于看 cached_tokens。
#   3. --chunked-prefill-size / --max-prefill-tokens / page-size / cuda-graph-bs 全部参数化。
#   4. MTP(DSPARK) 默认关闭（原脚本里是注释状态），ENABLE_MTP=1 打开。
#   5. 保留全部 SGLANG_OPT_* / WAR barrier / prefill-delayer / HCCL 环境变量。
#   6. 未加 --quantization modelslim（GLM 需要，DSV4-Flash 走模型自带配置）。
#
# 排障提示（DSV4 + HiCache 特有的）：
#   * `Unsupported Mooncake hybrid pool name: ...` 或 sidecar 未注册：
#     DSV4 的 C4/C128/INDEXER 侧池要一起进 L3，属于多段注册路径。
#   * `C128 need: X pages, C128 available: Y pages`：C128 侧池只有几十页，
#     长跑会被打满（B105 的 #1332 加了准入闸门）。
#   * flush 之后 L3 `cached_tokens=0`：先排落盘延迟（脚本等待不足），
#     再看 server_args 里的 hicache_mem_layout / write_policy 是否和 GLM 那套一致。
# =============================================================================

```