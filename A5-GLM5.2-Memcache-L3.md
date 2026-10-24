```shell

#!/bin/bash
# =============================================================================
# GLM-5.2-W8A8C8 双机混部 + HiCache L3 (Ascend MemCache / device_sdma)
# 同一脚本跑在两台上，按本机 IP 自动判定 node_rank 并补齐多机参数。
#   node 0: 141.61.41.195   node 1: 141.61.41.196
# 用法（每台容器内）:  bash launch_glm52_a5_mf_sdma.sh
# =============================================================================

echo performance | tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor >/dev/null 2>&1
sysctl -w vm.swappiness=0 >/dev/null 2>&1
sysctl -w kernel.numa_balancing=0 >/dev/null 2>&1
sysctl -w kernel.sched_migration_cost_ns=50000 >/dev/null 2>&1

export SGLANG_SET_CPU_AFFINITY=1
unset https_proxy http_proxy HTTPS_PROXY HTTP_PROXY ASCEND_LAUNCH_BLOCKING
source /usr/local/Ascend/ascend-toolkit/set_env.sh
source /usr/local/Ascend/nnal/atb/set_env.sh

NODE_IP=('141.61.41.195' '141.61.41.196')
MODEL_PATH=/mnt/share/w00936111/GLM-5.2-W8A8C8-mxfp8
PORT=30000
META_PORT=5101
CONFIG_PORT=6101
METRICS_PORT=8101
LOG_DIR=/home/gjs/glm/logs/a5_mfmemcache
mkdir -p "$LOG_DIR"

LOCAL_HOST1=$(hostname -I | awk '{print $1}')
LOCAL_HOST2=$(hostname -I | awk '{print $2}')

for i in "${!NODE_IP[@]}"; do
    if [[ "$LOCAL_HOST1" == "${NODE_IP[$i]}" || "$LOCAL_HOST2" == "${NODE_IP[$i]}" ]]; then
        echo "role=mixed node=${NODE_IP[$i]} node_rank=$i"

        export DEEPEP_HCCL_BUFFSIZE=2048
        export HCCL_CONNECT_TIMEOUT=300
        export HCCL_EXEC_TIMEOUT=68
        export HCCL_OP_EXPANSION_MODE=AIV
        export ACL_DEVICE_SYNC_TIMEOUT=60
        export PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
        export STREAMS_PER_DEVICE=32
        export ASCEND_USE_FIA=1
        export SGLANG_NPU_USE_MLAPO=1
        export SGLANG_DEEPEP_NUM_MAX_DISPATCH_TOKENS_PER_RANK=35
        export SGLANG_SCHEDULER_DECREASE_PREFILL_IDLE=1
        export SGLANG_PREFILL_DELAYER_MAX_DELAY_PASSES=200
        export SGLANG_ENABLE_SPEC_V2=1
        export SGLANG_ENABLE_OVERLAP_PLAN_STREAM=1
        export TRANSFORMERS_VERBOSITY=error
        export HCCL_HOST_SOCKET_PORT_RANGE=auto
        export GLOO_SOCKET_IFNAME=data0.173
        unset HCCL_IF_IP HCCL_SOCKET_FAMILY RANK_TABLE_FILE 2>/dev/null || true

        # L3: Ascend MemCache(device_sdma)，memfabric 需 1.3.x/1.1.x
        MF130=${MF130:-/home/gjs/mf114}
        export PYTHONPATH="$MF130:$PYTHONPATH"
        export LD_LIBRARY_PATH="$MF130/memfabric_hybrid/lib:$LD_LIBRARY_PATH"
        export MF_CONFIG_STORE_URL="tcp://${NODE_IP[0]}:24666"
        export ASCEND_MF_STORE_URL="tcp://${NODE_IP[0]}:24666"
        export MF_PROTOCOL=device_sdma
        L3_CONFIG="{\"meta_service_url\":\"tcp://${NODE_IP[0]}:${META_PORT}\",\"config_store_url\":\"tcp://${NODE_IP[0]}:${CONFIG_PORT}\",\"metrics_url\":\"http://${NODE_IP[0]}:${METRICS_PORT}\",\"log_level\":\"warn\",\"world_size\":16,\"protocol\":\"${MF_PROTOCOL}\",\"dram_size\":\"4GB\",\"hbm_size\":\"1GB\",\"max_dram_size\":\"64GB\",\"max_hbm_size\":\"4GB\"}"

        if [[ $i -eq 0 ]]; then
            cat > "$LOG_DIR/meta.json" <<JSON
{"meta_service_url":"tcp://${NODE_IP[0]}:${META_PORT}","config_store_url":"tcp://${NODE_IP[0]}:${CONFIG_PORT}","metrics_url":"http://${NODE_IP[0]}:${METRICS_PORT}","log_level":"warn","log_path":"$LOG_DIR/meta"}
JSON
            rm -f /tmp/mmc_meta_service.lock
            nohup python3 -m sglang.srt.mem_cache.storage.npu_memcache.start_meta_service --config_path "$LOG_DIR/meta.json" \
              > "$LOG_DIR/meta.log" 2>&1 &
            sleep 12
        fi

        nohup python3 -m sglang.launch_server \
          --model-path "$MODEL_PATH" \
          --served-model-name glm52 \
          --tp-size 16 --nnodes 2 --node-rank "$i" --dist-init-addr "${NODE_IP[0]}:5000" \
          --trust-remote-code --device npu --attention-backend ascend --watchdog-timeout 9000 \
          --max-running-requests 52 --mem-fraction-static 0.84 --quantization modelslim \
          --max-prefill-tokens 2048000 --max-total-tokens 65536 --chunked-prefill-size 65536 \
          --kv-cache-dtype fp8_e4m3 --speculative-draft-kv-cache-dtype bf16 \
          --dp 4 --enable-dp-attention --enable-dp-lm-head \
          --moe-a2a-backend deepep --deepep-mode auto --load-balance-method round_robin \
          --speculative-algorithm NEXTN --speculative-num-steps 4 --speculative-eagle-topk 1 --speculative-num-draft-tokens 5 \
          --enable-metrics --enable-cache-report \
          --enable-hierarchical-cache --hicache-io-backend kernel_ascend \
          --hicache-ratio 2 --hicache-write-policy write_through \
          --hicache-storage-backend npu_memcache \
          --hicache-storage-backend-extra-config "$L3_CONFIG" \
          --hicache-storage-prefetch-policy wait_complete \
          --host "${NODE_IP[$i]}" --port "$PORT" \
          > "$LOG_DIR/server_$i.log" 2>&1 &
        break
    fi
done


```