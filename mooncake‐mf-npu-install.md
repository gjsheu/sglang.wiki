```

#!/usr/bin/env bash
# =============================================================================
# build_mooncake_memfabric_onestep.sh
# 一键构建 Mooncake（USE_MEMFABRIC=ON，MemFabric transport）
#
# 说明：
#   - 镜像自带 memfabric_hybrid 1.3.0 缺少 mooncake transport 需要的 batch API
#     （smem_trans_batch_copy / batch_status_query），本脚本会从 gitcode 克隆
#     memfabric_hybrid 源码、构建 wheel 并安装（固定到已知可用 commit）。
#   - 构建产物：$BUILD_ROOT/wheels/mooncake_transfer_engine-*.whl
#
# 用法（容器内）：
#   bash build_mooncake_memfabric_onestep.sh
#
# 环境变量：
#   MOONCAKE_SRC       源码目录（默认 /home/gjs/mooncake-src）
#   BUILD_ROOT         构建目录（默认 /home/gjs/mooncake-build-memfabric）
#   MEMFABRIC_SRC      memfabric 源码目录（默认 /home/gjs/memfabric-src）
#   MEMFABRIC_COMMIT   固定 commit（默认 24f5696c，含 batch API）
#   MOONCAKE_COMMIT    mooncake commit（默认 42358c4）
#   MF_PROTOCOL        冒烟测试用的传输类型（默认 device_sdma）
#   BUILD_JOBS         cmake 并行度（默认 12）
#   USE_CN_MIRROR      auto|0|1
#   INSECURE           1=跳过 TLS 证书校验（企业代理 MITM）
#   SKIP_MEMFABRIC     1=已装好合规 memfabric 时跳过构建
#   YLT_PREFETCH       1=自带超时下载 yalantinglibs；0=交给 cmake
#   SKIP_SMOKE         1=跳过 memfabric transport 冒烟测试
# =============================================================================
set -eo pipefail

MOONCAKE_SRC=${MOONCAKE_SRC:-/home/gjs/mooncake-src}
BUILD_ROOT=${BUILD_ROOT:-/home/gjs/mooncake-build-memfabric}
MEMFABRIC_SRC=${MEMFABRIC_SRC:-/home/gjs/memfabric-src}
MEMFABRIC_COMMIT=${MEMFABRIC_COMMIT:-24f5696c}
MOONCAKE_COMMIT=${MOONCAKE_COMMIT:-42358c4}
MF_PROTOCOL=${MF_PROTOCOL:-device_sdma}
BUILD_JOBS=${BUILD_JOBS:-12}
USE_CN_MIRROR=${USE_CN_MIRROR:-auto}
INSECURE=${INSECURE:-0}
SKIP_MEMFABRIC=${SKIP_MEMFABRIC:-0}
YLT_PREFETCH=${YLT_PREFETCH:-1}
SKIP_SMOKE=${SKIP_SMOKE:-0}
GH_MIRROR_PREFIX="${ASCEND_GITHUB_MIRROR_URLS:-}"

YLT_COMMIT=7801bc9ad9021781f15217552214e325a1cf7373
YLT_SHA256=2a4b93c256c09fa84e1507bf4d5b33571ee47a4e2c65316ca255680ad3cdfc1e
YLT_URL="${GH_MIRROR_PREFIX}https://github.com/alibaba/yalantinglibs/archive/${YLT_COMMIT}.tar.gz"
YLT_URL_GHFAST="https://ghfast.top/https://github.com/alibaba/yalantinglibs/archive/${YLT_COMMIT}.tar.gz"
YLT_URL_KKGITHUB="https://kkgithub.com/alibaba/yalantinglibs/archive/${YLT_COMMIT}.tar.gz"

CANN_ENV=""
for c in /usr/local/Ascend/cann-9.1.0/set_env.sh /usr/local/Ascend/ascend-toolkit/latest/set_env.sh; do
  [ -f "$c" ] && CANN_ENV="$c" && break
done

TIMEOUT_BIN=""
command -v timeout >/dev/null 2>&1 && TIMEOUT_BIN=timeout
export GIT_TERMINAL_PROMPT=0
CURL_TLS=""; PIP_TRUSTED=""
if [ "$INSECURE" = "1" ]; then
  CURL_TLS="-k"; export GIT_SSL_NO_VERIFY=1
  PIP_TRUSTED="--trusted-host pypi.org --trusted-host files.pythonhosted.org --trusted-host mirrors.tuna.tsinghua.edu.cn"
fi

TS()   { date +%H:%M:%S; }
info() { echo -e "[$(TS)] \033[32m[INFO]\033[0m $*"; }
warn() { echo -e "[$(TS)] \033[33m[WARN]\033[0m $*"; }
die()  { echo -e "[$(TS)] \033[31m[ERROR]\033[0m $*" >&2; exit 1; }
run_to() { local t=$1; shift; if [ -n "$TIMEOUT_BIN" ]; then "$TIMEOUT_BIN" "$t" "$@"; else "$@"; fi; }

info "build mooncake WITH memfabric transport（MF_PROTOCOL=$MF_PROTOCOL）"

# ----------------------------- 0. 预检 -----------------------------
info "========== [0/7] 预检 =========="
[ -d "$MOONCAKE_SRC" ] && [ -f "$MOONCAKE_SRC/pyproject.toml" ] || die "找不到 mooncake 源码: $MOONCAKE_SRC"
[ -n "$CANN_ENV" ] || die "找不到 CANN set_env.sh（需在 NPU 容器内执行）"
[ "$INSECURE" = "1" ] && warn "INSECURE=1：跳过 TLS 校验"
mkdir -p "$BUILD_ROOT" "$BUILD_ROOT/wheels" "$BUILD_ROOT/build"

# ----------------------------- 1. apt -----------------------------
info "========== [1/7] 检查 apt 源 =========="
apt_try() { run_to 180 apt-get update -o Acquire::ForceIPv4=true -o Acquire::http::Timeout=10 -o Acquire::Retries=1 >/dev/null 2>&1; }
use_mirror() {
  local base
  case "$1" in tuna) base="mirrors.tuna.tsinghua.edu.cn";; aliyun) base="mirrors.aliyun.com";; *) return 1;; esac
  for f in /etc/apt/sources.list /etc/apt/sources.list.d/*.list; do
    [ -f "$f" ] || continue
    sed -i.bak -e "s|http://archive.ubuntu.com/ubuntu|http://$base/ubuntu|g" \
      -e "s|http://ports.ubuntu.com/ubuntu-ports|http://$base/ubuntu-ports|g" \
      -e "s|http://security.ubuntu.com/ubuntu|http://$base/ubuntu|g" "$f" 2>/dev/null || true
  done
}
APT_OK=0
apt_try && APT_OK=1 && info "默认 apt 源可用"
if [ "$APT_OK" = "0" ] && [ "$USE_CN_MIRROR" != "0" ]; then
  for m in tuna aliyun; do use_mirror "$m"; apt_try && { APT_OK=1; info "已切换到 $m 镜像"; break; }; done
fi
[ "$APT_OK" = "1" ] || die "apt-get update 失败"

# ----------------------------- 2. 系统依赖 -----------------------------
info "========== [2/7] 安装系统依赖（可能 1-3 分钟）=========="
APT_PKGS="build-essential cmake git wget libibverbs-dev librdmacm-dev \
libgoogle-glog-dev libgflags-dev libjsoncpp-dev libunwind-dev libnuma-dev \
libpython3-dev libboost-dev libssl-dev libyaml-cpp-dev libcurl4-openssl-dev \
libhiredis-dev libzmq3-dev libzstd-dev libxxhash-dev pkg-config patchelf \
mpich libmpich-dev ninja-build"
run_to 900 env DEBIAN_FRONTEND=noninteractive apt-get install -y $APT_PKGS 2>&1 | tail -3
apt purge -y openmpi-bin libopenmpi-dev >/dev/null 2>&1 || true
info "系统依赖完成"

# ----------------------------- 3. msgpack.hpp -----------------------------
info "========== [3/7] 检查 msgpack.hpp =========="
if [ -f /usr/include/msgpack.hpp ] || [ -f /usr/local/include/msgpack.hpp ]; then
  info "msgpack.hpp 已存在"
elif run_to 120 env DEBIAN_FRONTEND=noninteractive apt-get install -y libmsgpack-cxx-dev >/dev/null 2>&1 && [ -f /usr/include/msgpack.hpp ]; then
  info "apt 安装 msgpack-cxx 成功"
else
  warn "下载源码编译 msgpack-c cpp-7.0.0"
  M_URL="${GH_MIRROR_PREFIX}https://github.com/msgpack/msgpack-c/archive/refs/tags/cpp-7.0.0.tar.gz"
  TMPD=$(mktemp -d); MSGPACK_OK=0
  for u in "$M_URL" "https://ghfast.top/https://github.com/msgpack/msgpack-c/archive/refs/tags/cpp-7.0.0.tar.gz" "https://kkgithub.com/msgpack/msgpack-c/archive/refs/tags/cpp-7.0.0.tar.gz"; do
    if run_to 180 curl $CURL_TLS -fsSL -o "$TMPD/msgpack.tar.gz" "$u"; then
      tar -xzf "$TMPD/msgpack.tar.gz" -C "$TMPD" 2>/dev/null && { MSGPACK_OK=1; break; }
    fi
  done
  if [ "$MSGPACK_OK" = "1" ] && ( cd "$TMPD"/msgpack-c-cpp-7.0.0 && mkdir -p build && cd build \
       && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local >/dev/null && make -j"$BUILD_JOBS" >/dev/null && make install >/dev/null ); then
    rm -rf "$TMPD"; info "msgpack-c 源码安装完成"
  else
    rm -rf "$TMPD"
    die "msgpack-c 下载/安装失败。若报 self-signed certificate，加 INSECURE=1 重跑；或拷 /usr/include/msgpack.hpp"
  fi
fi

# ----------------------------- 4. Python 构建后端 -----------------------------
info "========== [4/7] 安装 Python 构建后端 =========="
PIP_OPTS="--timeout 30 --retries 2 $PIP_TRUSTED"
run_to 300 python3 -m pip install $PIP_OPTS "scikit-build-core>=1.0" "pybind11>=2.13" "numpy>=1.24" "setuptools>=61" "wheel>=0.40" 2>&1 | tail -2 \
  || run_to 300 python3 -m pip install --timeout 30 --retries 2 -i https://pypi.tuna.tsinghua.edu.cn/simple \
       "scikit-build-core>=1.0" "pybind11>=2.13" "numpy>=1.24" "setuptools>=61" "wheel>=0.40" 2>&1 | tail -2 \
  || die "Python 构建后端安装失败"
info "Python 构建后端就绪"

# ----------------------------- 5. memfabric（带 batch API） -----------------------------
info "========== [5/7] 准备 memfabric_hybrid（需要 batch API） =========="
mf_check() {
  python3 - <<'PY' 2>/dev/null || return 1
import sys, os, subprocess
try:
    from memfabric_hybrid import __file__ as f
    lib = os.path.join(os.path.dirname(f), "lib", "libmf_smem.so")
    out = subprocess.run(["nm", "-D", lib], capture_output=True, text=True).stdout
    need = ["smem_trans_get_rpc_port", "smem_trans_batch_copy", "smem_trans_batch_status_query"]
    missing = [s for s in need if (" %s\n" % s) not in out.replace("\r", "")]
    sys.exit(1 if missing else 0)
except Exception:
    sys.exit(1)
PY
}
if [ "$SKIP_MEMFABRIC" = "1" ]; then
  info "SKIP_MEMFABRIC=1，跳过 memfabric 构建"
elif mf_check; then
  info "已安装的 memfabric_hybrid 含 batch API，跳过"
else
  warn "当前 memfabric 缺少 batch API，从 gitcode 克隆源码构建 wheel"
  if [ ! -d "$MEMFABRIC_SRC/.git" ]; then
    rm -rf "$MEMFABRIC_SRC"
    run_to 300 git clone https://gitcode.com/Ascend/memfabric_hybrid.git "$MEMFABRIC_SRC" \
      || die "memfabric 源码下载失败（gitcode 不通？）"
  fi
  ( cd "$MEMFABRIC_SRC" && run_to 60 git checkout "$MEMFABRIC_COMMIT" 2>/dev/null ) || warn "checkout $MEMFABRIC_COMMIT 失败，使用 HEAD"
  source "$CANN_ENV"
  export PYTHON_HOME="$(python3 -c 'import sys; print(sys.prefix)')"
  export LD_LIBRARY_PATH="$PYTHON_HOME/lib:$LD_LIBRARY_PATH"
  ( cd "$MEMFABRIC_SRC" && run_to 1800 bash script/build.sh RELEASE OFF OFF ON ON NPU OFF OFF ON OFF OFF cmake OFF > "$BUILD_ROOT/memfabric_build.log" 2>&1 ) \
    || { tail -20 "$BUILD_ROOT/memfabric_build.log" >&2; die "memfabric 构建失败，见 $BUILD_ROOT/memfabric_build.log"; }
  MF_WHEEL=$(ls -t "$MEMFABRIC_SRC"/output/memfabric_hybrid/wheel/memfabric_hybrid-*.whl 2>/dev/null | head -1 || true)
  [ -n "$MF_WHEEL" ] || die "未生成 memfabric wheel"
  info "memfabric wheel: $MF_WHEEL"
  run_to 300 python3 -m pip install --force-reinstall --no-deps "$MF_WHEEL" 2>&1 | tail -2
  mf_check || die "memfabric wheel 安装后仍缺 batch API 符号"
  info "memfabric_hybrid 已升级（含 batch API）"
fi

# ----------------------------- 6. yalantinglibs -----------------------------
info "========== [6/7] 准备 yalantinglibs =========="
YLT_ARGS=()
if [ "$YLT_PREFETCH" = "1" ]; then
  YLT_SRC="$BUILD_ROOT/ylt-src"
  if [ ! -f "$YLT_SRC/CMakeLists.txt" ]; then
    info "下载 yalantinglibs（github/ghfast/kkgithub，每个最长 5 分钟，SHA256 校验）..."
    mkdir -p "$YLT_SRC"; YLT_DL=0
    for u in "$YLT_URL" "$YLT_URL_GHFAST" "$YLT_URL_KKGITHUB"; do
      if run_to 300 curl $CURL_TLS -fsSL -o "$BUILD_ROOT/ylt.tar.gz" "$u"; then
        if echo "$YLT_SHA256  $BUILD_ROOT/ylt.tar.gz" | sha256sum -c - >/dev/null 2>&1; then
          tar -xzf "$BUILD_ROOT/ylt.tar.gz" -C "$YLT_SRC" --strip-components=1 2>/dev/null && YLT_DL=1
          [ "$YLT_DL" = "1" ] && break
          warn "解压失败，换下一个源"
        else
          warn "SHA256 不匹配，换下一个源"
        fi
      fi
    done
    rm -f "$BUILD_ROOT/ylt.tar.gz"
    [ "$YLT_DL" = "1" ] && [ -f "$YLT_SRC/CMakeLists.txt" ] || die "yalantinglibs 下载失败"
    info "yalantinglibs 下载完成"
  fi
  YLT_ARGS=(-Ccmake.define.FETCHCONTENT_SOURCE_DIR_YALANTINGLIBS="$YLT_SRC")
else
  info "yalantinglibs 交给 cmake FetchContent（YLT_PREFETCH=0）"
fi

# ----------------------------- 7. 构建 mooncake（memfabric） -----------------------------
info "========== [7/7] 构建 mooncake（USE_MEMFABRIC=ON，通常 5-10 分钟）=========="
source "$CANN_ENV"
( cd "$MOONCAKE_SRC" && git checkout "$MOONCAKE_COMMIT" 2>/dev/null ) || warn "checkout $MOONCAKE_COMMIT 失败，使用 HEAD"
export CMAKE_PREFIX_PATH="$(python3 -m pybind11 --cmakedir)${CMAKE_PREFIX_PATH:+:${CMAKE_PREFIX_PATH}}"
export CMAKE_BUILD_PARALLEL_LEVEL="$BUILD_JOBS"
export DEBIAN_FRONTEND=noninteractive
BUILD_LOG="$BUILD_ROOT/build.log"
if ! ( cd "$MOONCAKE_SRC" && python3 -m pip wheel . --verbose --no-deps --no-build-isolation \
    --wheel-dir "$BUILD_ROOT/wheels" -Cbuild-dir="$BUILD_ROOT/build" \
    "${YLT_ARGS[@]}" \
    -Ccmake.define.WITH_STORE=ON -Ccmake.define.USE_TENT=ON \
    -Ccmake.define.USE_MEMFABRIC=ON -Ccmake.define.USE_CUDA=OFF \
    -Ccmake.define.USE_ASCEND=OFF -Ccmake.define.USE_ASCEND_DIRECT=OFF \
    -Ccmake.define.WITH_STORE_RUST=OFF -Ccmake.define.WITH_STORE_RS=OFF \
    -Ccmake.define.WITH_STORE_GO=OFF -Ccmake.define.BUILD_UNIT_TESTS=OFF \
    -Ccmake.define.BUILD_EXAMPLES=OFF -Ccmake.define.BUILD_SHARED_LIBS=ON \
    -Ccmake.define.BUILD_BENCHMARK=OFF -Ccmake.define.ENABLE_DEBUG_SYMBOLS=OFF ) >"$BUILD_LOG" 2>&1
then
  tail -30 "$BUILD_LOG" >&2
  die "构建失败，详见 $BUILD_LOG"
fi
WHEEL=$(ls -t "$BUILD_ROOT"/wheels/mooncake_transfer_engine-*.whl 2>/dev/null | head -1 || true)
[ -n "$WHEEL" ] || die "未生成 wheel"
info "构建完成: $WHEEL"

# ----------------------------- 安装 + 自检 -----------------------------
info "安装 wheel..."
run_to 300 python3 -m pip install --force-reinstall --no-deps "$WHEEL" 2>&1 | tail -2
VERIFY_LOG="$BUILD_ROOT/verify.log"
bash -c "python3 -c \"import mooncake.engine; print('MOONCAKE_ENGINE_OK', flush=True); import os; os._exit(0)\" >\"$VERIFY_LOG\" 2>&1" 2>/dev/null || true
grep -q MOONCAKE_ENGINE_OK "$VERIFY_LOG" && info "mooncake.engine 导入 OK" || die "mooncake.engine 导入失败（见 $VERIFY_LOG）"
SO=$(python3 -c "import mooncake, os; print(os.path.join(os.path.dirname(mooncake.__file__), 'libtransfer_engine.so'))")
# 先落盘再 grep：避免 strings 被 grep -q 提前退出导致 SIGPIPE + pipefail 误判
strings "$SO" 2>/dev/null > "$BUILD_ROOT/strings.log" || true
if grep -q "MF_PROTOCOL" "$BUILD_ROOT/strings.log"; then
  info "memfabric transport 已编译进 libtransfer_engine.so"
else
  die "libtransfer_engine.so 未包含 memfabric transport（检查构建日志）"
fi

# ----------------------------- 冒烟测试 -----------------------------
if [ "$SKIP_SMOKE" = "1" ]; then
  info "SKIP_SMOKE=1，跳过 memfabric transport 冒烟测试"
else
  info "memfabric transport 冒烟测试（TENT + MF_PROTOCOL=$MF_PROTOCOL）..."
  SMOKE_DIR="$BUILD_ROOT/smoke"
  mkdir -p "$SMOKE_DIR"
  cat > "$SMOKE_DIR/tent_memfabric.json" <<'JSON'
{
    "local_segment_name": "",
    "metadata_type": "p2p",
    "metadata_servers": "127.0.0.1:2379",
    "rpc_server_hostname": "127.0.0.1",
    "rpc_server_port": 0,
    "log_level": "info",
    "transports": { "memfabric": { "enable": true } },
    "policy": [ { "name": "memfabric_memory", "segment_type": "memory", "transports": ["memfabric"] } ]
}
JSON
  cat > "$SMOKE_DIR/smoke_tent_memfabric.py" <<'PYEOF'
import os, sys
import torch
try:
    import torch_npu  # noqa
except Exception:
    pass
torch.npu.set_device(0)
from mooncake.engine import TransferEngine
te = TransferEngine()
ret = te.initialize("127.0.0.1:12346", "P2PHANDSHAKE", "ascend", "")
print("initialize ret:", ret, flush=True)
assert ret == 0, "TransferEngine.initialize failed"
buf = torch.empty(1024 * 1024, dtype=torch.int8).npu()
r = te.register_memory(buf.data_ptr(), buf.nbytes)
print("register_memory ret:", r, flush=True)
assert r == 0, "register_memory failed"
print("SMOKE_TEST_DONE", flush=True)
import os as _os
_os._exit(0)
PYEOF
  MF_LIB="$(python3 -c 'import memfabric_hybrid, os; print(os.path.join(os.path.dirname(memfabric_hybrid.__file__), "lib"))')"
  SMOKE_LOG="$BUILD_ROOT/smoke.log"
  ( export MC_USE_TENT=1
    export MC_TENT_CONF="$SMOKE_DIR/tent_memfabric.json"
    export MF_PROTOCOL="$MF_PROTOCOL"
    export LD_LIBRARY_PATH="$MF_LIB:$LD_LIBRARY_PATH"
    export ASCEND_RT_VISIBLE_DEVICES=${ASCEND_RT_VISIBLE_DEVICES:-0}
    run_to 180 python3 "$SMOKE_DIR/smoke_tent_memfabric.py" >"$SMOKE_LOG" 2>&1 ) || true
  if grep -q "SMOKE_TEST_DONE" "$SMOKE_LOG" && grep -q "register_mem: ok\|register_mem ret: 0" "$SMOKE_LOG"; then
    info "冒烟测试通过：TENT + memfabric transport（$MF_PROTOCOL）加载并注册内存成功"
  else
    warn "冒烟测试未通过，见 $SMOKE_LOG（常见原因：MF_PROTOCOL 不匹配本机环境）"
    grep -a -E "Transport memfabric skipped|DeviceNotFound|error|ERROR" "$SMOKE_LOG" | head -5
  fi
fi

info "完成 ✅"
echo ""
echo "运行时环境（TENT + MemFabric）："
echo "  source $CANN_ENV"
echo "  export LD_LIBRARY_PATH=\"$(python3 -c 'import memfabric_hybrid, os; print(os.path.join(os.path.dirname(memfabric_hybrid.__file__), "lib"))'):\$LD_LIBRARY_PATH\""
echo "  export MC_USE_TENT=1"
echo "  export MC_TENT_CONF=$BUILD_ROOT/smoke/tent_memfabric.json"
echo "  export MF_PROTOCOL=$MF_PROTOCOL    # 或 device_rdma / host_rdma / device_urma / device_uboe"
echo ""
echo "已知限制（A3 + HDK 25.5.1）：store 的 host-pinned 内存注册受限（见 DIAGNOSIS.md）；"
echo "  SGLang L3 用 mooncake 建议走经典路径（launch_qwen_mooncake.sh）。"

```