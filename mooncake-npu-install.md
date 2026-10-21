```shell
#!/usr/bin/env bash
# =============================================================================
# install_mooncake_b100.sh — 一键安装 Mooncake（Ascend Direct，带 store）
#
# 用法（容器内）：
#   bash install_mooncake_b100.sh
# 从宿主机：
#   docker exec -it <容器名> bash /path/install_mooncake_b100.sh
#
# 所有网络操作都带超时，卡住会明确报错而不是挂死。
# 网络受限（github 不通）时：
#   export ASCEND_GITHUB_MIRROR_URLS=https://ghfast.top/
#
# 环境变量：
#   MOONCAKE_SRC    源码目录（默认 /home/gjs/mooncake-src）
#   BUILD_ROOT      构建目录（默认 /home/gjs/mooncake-build-b100）
#   MOONCAKE_COMMIT 源码 checkout 的 commit（默认 42358c4）
#   BUILD_JOBS      cmake 并行度（默认 12）
#   USE_CN_MIRROR   auto|0|1（默认 auto：apt 失败自动换 tuna/aliyun）
#   INSTALL_GRPC    1/0（默认 0）
#   PIP_INDEX       pip 源（默认官方，失败自动试 tuna）
#   SKIP_BUILD      1=只装依赖不构建（默认 0）
#   YLT_PREFETCH    1/0（默认 1：自带超时地用 curl 下载 yalantinglibs；
#                   0=交给 cmake FetchContent 下载）
# =============================================================================
set -eo pipefail

# ----------------------------- 配置 -----------------------------
MOONCAKE_SRC=${MOONCAKE_SRC:-/home/gjs/mooncake-src}
BUILD_ROOT=${BUILD_ROOT:-/home/gjs/mooncake-build-b100}
MOONCAKE_COMMIT=${MOONCAKE_COMMIT:-42358c4}
BUILD_JOBS=${BUILD_JOBS:-12}
USE_CN_MIRROR=${USE_CN_MIRROR:-auto}
INSTALL_GRPC=${INSTALL_GRPC:-0}
PIP_INDEX=${PIP_INDEX:-}
SKIP_BUILD=${SKIP_BUILD:-0}
YLT_PREFETCH=${YLT_PREFETCH:-1}
GH_MIRROR_PREFIX="${ASCEND_GITHUB_MIRROR_URLS:-}"
INSECURE=${INSECURE:-0}

# 企业代理 MITM（自签 CA）环境下 curl/git/pip 会证书校验失败：
#   INSECURE=1 跳过证书校验；或把代理 CA 装到 /usr/local/share/ca-certificates/ 后
#   update-ca-certificates
CURL_TLS=""
PIP_TRUSTED=""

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
export GIT_TERMINAL_PROMPT=0          # git 不弹交互提示，避免挂住

TS()   { date +%H:%M:%S; }
info() { echo -e "[$(TS)] \033[32m[INFO]\033[0m $*"; }
warn() { echo -e "[$(TS)] \033[33m[WARN]\033[0m $*"; }
die()  { echo -e "[$(TS)] \033[31m[ERROR]\033[0m $*" >&2; exit 1; }
# run_to <秒> <命令...>：超时执行（无 timeout 命令时退化为直接执行）
run_to() {
  local t=$1; shift
  if [ -n "$TIMEOUT_BIN" ]; then "$TIMEOUT_BIN" "$t" "$@"; else "$@"; fi
}

if [ "$INSECURE" = "1" ]; then
  CURL_TLS="-k"
  export GIT_SSL_NO_VERIFY=1
  PIP_TRUSTED="--trusted-host pypi.org --trusted-host files.pythonhosted.org --trusted-host mirrors.tuna.tsinghua.edu.cn"
fi

info "install_mooncake_b100.sh 开始（源码: $MOONCAKE_SRC, 构建: $BUILD_ROOT）"
[ "$INSECURE" = "1" ] && warn "INSECURE=1：已跳过 TLS 证书校验（curl -k / GIT_SSL_NO_VERIFY / pip --trusted-host）"

# ----------------------------- 0. 预检 -----------------------------
info "========== [0/6] 预检 =========="
[ -d "$MOONCAKE_SRC" ] || die "找不到 mooncake 源码目录: $MOONCAKE_SRC（请先 clone/拷贝并设置 MOONCAKE_SRC）"
[ -f "$MOONCAKE_SRC/pyproject.toml" ] || die "$MOONCAKE_SRC 不是 mooncake 源码（缺 pyproject.toml）"
[ -n "$CANN_ENV" ] || die "找不到 CANN set_env.sh（需在 NPU 容器内执行）"
AVAIL_KB=$(df -Pk "$(dirname "$BUILD_ROOT")" 2>/dev/null | awk 'NR==2 {print $4}')
if [ -n "$AVAIL_KB" ] && [ "$AVAIL_KB" -lt 10485760 ]; then
  warn "构建分区可用空间仅 $((AVAIL_KB/1024)) MB（建议 >= 10GB），可能失败"
fi
info "CANN: $CANN_ENV"

# ----------------------------- 1. apt 源 -----------------------------
info "========== [1/6] 检查 apt 源（最长 3 分钟）=========="
apt_try() { run_to 180 apt-get update -o Acquire::ForceIPv4=true -o Acquire::http::Timeout=10 -o Acquire::Retries=1 >/dev/null 2>&1; }
use_mirror() {  # $1 = 镜像域名（tuna/aliyun）
  local host base
  case "$1" in
    tuna)   base="mirrors.tuna.tsinghua.edu.cn" ;;
    aliyun) base="mirrors.aliyun.com" ;;
    *) return 1 ;;
  esac
  for f in /etc/apt/sources.list /etc/apt/sources.list.d/*.list; do
    [ -f "$f" ] || continue
    sed -i.bak \
      -e "s|http://archive.ubuntu.com/ubuntu|http://$base/ubuntu|g" \
      -e "s|http://ports.ubuntu.com/ubuntu-ports|http://$base/ubuntu-ports|g" \
      -e "s|http://security.ubuntu.com/ubuntu|http://$base/ubuntu|g" \
      "$f" 2>/dev/null || true
  done
}
APT_OK=0
if apt_try; then APT_OK=1; info "默认 apt 源可用"; fi
if [ "$APT_OK" = "0" ] && [ "$USE_CN_MIRROR" != "0" ]; then
  for m in tuna aliyun; do
    warn "默认源失败，切换 $m 镜像"
    use_mirror "$m"
    if apt_try; then APT_OK=1; info "已切换到 $m 镜像"; break; fi
  done
fi
[ "$APT_OK" = "1" ] || die "apt-get update 失败（检查网络/代理，或设置 USE_CN_MIRROR=1 后重试）"

# ----------------------------- 2. 系统依赖 -----------------------------
info "========== [2/6] 安装系统依赖（可能 1-3 分钟）=========="
APT_PKGS="build-essential cmake git wget libibverbs-dev librdmacm-dev \
libgoogle-glog-dev libgflags-dev libjsoncpp-dev libunwind-dev libnuma-dev \
libpython3-dev libboost-dev libssl-dev libyaml-cpp-dev libcurl4-openssl-dev \
libhiredis-dev libzmq3-dev libzstd-dev libxxhash-dev pkg-config patchelf \
mpich libmpich-dev"
[ "$INSTALL_GRPC" = "1" ] && APT_PKGS="$APT_PKGS libgrpc-dev libgrpc++-dev libprotobuf-dev protobuf-compiler-grpc"
run_to 900 env DEBIAN_FRONTEND=noninteractive apt-get install -y $APT_PKGS 2>&1 | tail -3
apt purge -y openmpi-bin libopenmpi-dev >/dev/null 2>&1 || true
info "系统依赖完成"

# ----------------------------- 3. msgpack.hpp -----------------------------
info "========== [3/6] 检查 msgpack.hpp =========="
if [ -f /usr/include/msgpack.hpp ] || [ -f /usr/local/include/msgpack.hpp ]; then
  info "msgpack.hpp 已存在，跳过"
elif run_to 120 env DEBIAN_FRONTEND=noninteractive apt-get install -y libmsgpack-cxx-dev >/dev/null 2>&1 && [ -f /usr/include/msgpack.hpp ]; then
  info "apt 安装 msgpack-cxx 成功"
else
  warn "apt 无 msgpack-cxx（jammy 不提供），下载源码编译"
  M_URL="${GH_MIRROR_PREFIX}https://github.com/msgpack/msgpack-c/archive/refs/tags/cpp-7.0.0.tar.gz"
  TMPD=$(mktemp -d)
  MSGPACK_OK=0
  for u in "$M_URL" "https://ghfast.top/https://github.com/msgpack/msgpack-c/archive/refs/tags/cpp-7.0.0.tar.gz" "https://kkgithub.com/msgpack/msgpack-c/archive/refs/tags/cpp-7.0.0.tar.gz"; do
    if run_to 180 curl $CURL_TLS -fsSL -o "$TMPD/msgpack.tar.gz" "$u"; then
      if tar -xzf "$TMPD/msgpack.tar.gz" -C "$TMPD" 2>/dev/null; then
        MSGPACK_OK=1; break
      fi
    fi
  done
  if [ "$MSGPACK_OK" = "1" ] && ( cd "$TMPD"/msgpack-c-cpp-7.0.0 && mkdir -p build && cd build \
       && cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local >/dev/null && make -j"$BUILD_JOBS" >/dev/null \
       && make install >/dev/null ); then
    rm -rf "$TMPD"
    info "msgpack-c 源码安装完成"
  else
    rm -rf "$TMPD"
    die "msgpack-c 下载/安装失败（已尝试 github/ghfast/kkgithub）。
    若报 'self-signed certificate in certificate chain'（企业代理 MITM），请：
      a) 加 export INSECURE=1 重跑（跳过证书校验），或
      b) 把代理根证书安装到 /usr/local/share/ca-certificates/ 后 update-ca-certificates
    或从其它机器拷贝 /usr/include/msgpack.hpp 与 /usr/include/msgpack/ 到本机后重跑。"
  fi
fi

# ----------------------------- 4. Python 构建后端 -----------------------------
info "========== [4/6] 安装 Python 构建后端 =========="
PIP_OPTS="--timeout 30 --retries 2 $PIP_TRUSTED"
[ -n "$PIP_INDEX" ] && PIP_OPTS="$PIP_OPTS -i $PIP_INDEX"
if ! run_to 300 python3 -m pip install $PIP_OPTS "scikit-build-core>=1.0" "pybind11>=2.13" "numpy>=1.24" "setuptools>=61" 2>&1 | tail -2; then
  warn "pip 默认源失败，改用 tuna pypi 重试"
  run_to 300 python3 -m pip install --timeout 30 --retries 2 -i https://pypi.tuna.tsinghua.edu.cn/simple \
    "scikit-build-core>=1.0" "pybind11>=2.13" "numpy>=1.24" "setuptools>=61" 2>&1 | tail -2 \
    || die "Python 构建后端安装失败（检查 pypi 网络，或设置 PIP_INDEX）"
fi
info "Python 构建后端就绪"

if [ "$SKIP_BUILD" = "1" ]; then
  info "SKIP_BUILD=1：依赖安装完成，跳过构建"
  exit 0
fi

# ----------------------------- 5. 构建 -----------------------------
info "========== [5/6] 构建 mooncake wheel（Ascend Direct）=========="
mkdir -p "$BUILD_ROOT/wheels" "$BUILD_ROOT/build"
# 清理旧缓存：若缓存的 FETCHCONTENT_SOURCE_DIR_YALANTINGLIBS 指向已不存在的路径，会阻止下载
if [ -f "$BUILD_ROOT/build/CMakeCache.txt" ]; then
  STALE=$(grep -o "FETCHCONTENT_SOURCE_DIR_YALANTINGLIBS:PATH=[^ ]*" "$BUILD_ROOT/build/CMakeCache.txt" 2>/dev/null | head -1 | cut -d= -f2 || true)
  if [ -n "$STALE" ] && [ ! -d "$STALE" ]; then
    warn "旧构建缓存指向已删除的 yalantinglibs（$STALE），清理构建目录"
    rm -rf "$BUILD_ROOT/build"
  fi
fi
source "$CANN_ENV"
( cd "$MOONCAKE_SRC" && git checkout "$MOONCAKE_COMMIT" 2>/dev/null ) || warn "checkout $MOONCAKE_COMMIT 失败，使用当前 HEAD"

YLT_ARGS=()
if [ "$YLT_PREFETCH" = "1" ]; then
  YLT_SRC="$BUILD_ROOT/ylt-src"
  if [ ! -f "$YLT_SRC/CMakeLists.txt" ]; then
    info "下载 yalantinglibs（github/ghfast/kkgithub，每个最长 5 分钟，SHA256 校验）..."
    mkdir -p "$YLT_SRC"
    YLT_DL=0
    for u in "$YLT_URL" "$YLT_URL_GHFAST" "$YLT_URL_KKGITHUB"; do
      if run_to 300 curl $CURL_TLS -fsSL -o "$BUILD_ROOT/ylt.tar.gz" "$u"; then
        if echo "$YLT_SHA256  $BUILD_ROOT/ylt.tar.gz" | sha256sum -c - >/dev/null 2>&1; then
          tar -xzf "$BUILD_ROOT/ylt.tar.gz" -C "$YLT_SRC" --strip-components=1 2>/dev/null && YLT_DL=1
          [ "$YLT_DL" = "1" ] && break
          warn "解压失败，换下一个源"
        else
          warn "SHA256 校验失败（$u），换下一个源"
        fi
      fi
    done
    rm -f "$BUILD_ROOT/ylt.tar.gz"
    [ "$YLT_DL" = "1" ] && [ -f "$YLT_SRC/CMakeLists.txt" ] || die "yalantinglibs 下载失败（已尝试 github/ghfast/kkgithub）。
    请检查网络，或设置 ASCEND_GITHUB_MIRROR_URLS=https://ghfast.top/ 后重跑。"
    info "yalantinglibs 下载完成: $YLT_SRC"
  fi
  YLT_ARGS=(-Ccmake.define.FETCHCONTENT_SOURCE_DIR_YALANTINGLIBS="$YLT_SRC")
else
  info "yalantinglibs 交给 cmake FetchContent 下载（YLT_PREFETCH=0，cmake 内部无超时）"
fi

export CMAKE_PREFIX_PATH="$(python3 -m pybind11 --cmakedir)${CMAKE_PREFIX_PATH:+:${CMAKE_PREFIX_PATH}}"
export CMAKE_BUILD_PARALLEL_LEVEL="$BUILD_JOBS"
export DEBIAN_FRONTEND=noninteractive
BUILD_LOG="$BUILD_ROOT/build.log"
info "开始编译（通常 3-10 分钟，无网络操作）..."
if ! ( cd "$MOONCAKE_SRC" && python3 -m pip wheel . --verbose --no-deps --no-build-isolation \
    --wheel-dir "$BUILD_ROOT/wheels" -Cbuild-dir="$BUILD_ROOT/build" \
    "${YLT_ARGS[@]}" \
    -Ccmake.define.WITH_STORE=ON -Ccmake.define.USE_TENT=ON \
    -Ccmake.define.USE_MEMFABRIC=OFF -Ccmake.define.USE_CUDA=OFF \
    -Ccmake.define.USE_ASCEND=OFF -Ccmake.define.USE_ASCEND_DIRECT=ON \
    -Ccmake.define.WITH_STORE_RUST=OFF -Ccmake.define.WITH_STORE_RS=OFF \
    -Ccmake.define.WITH_STORE_GO=OFF -Ccmake.define.BUILD_UNIT_TESTS=OFF \
    -Ccmake.define.BUILD_EXAMPLES=OFF -Ccmake.define.BUILD_SHARED_LIBS=ON \
    -Ccmake.define.BUILD_BENCHMARK=OFF -Ccmake.define.ENABLE_DEBUG_SYMBOLS=OFF ) >"$BUILD_LOG" 2>&1
then
  tail -30 "$BUILD_LOG" >&2
  die "构建失败，详见 $BUILD_LOG"
fi
WHEEL=$(ls -t "$BUILD_ROOT"/wheels/mooncake_transfer_engine-*.whl 2>/dev/null | head -1 || true)
[ -n "$WHEEL" ] || die "未生成 wheel，详见 $BUILD_LOG"
info "构建完成: $WHEEL"

# ----------------------------- 6. 安装 + 自检 -----------------------------
info "========== [6/6] 安装 + 自检 =========="
run_to 300 python3 -m pip install --force-reinstall --no-deps "$WHEEL" 2>&1 | tail -2
VERIFY_LOG="$BUILD_ROOT/verify.log"
bash -c "python3 -c \"import mooncake.engine; print('MOONCAKE_ENGINE_OK', flush=True); import os; os._exit(0)\" >\"$VERIFY_LOG\" 2>&1" 2>/dev/null || true
grep -q MOONCAKE_ENGINE_OK "$VERIFY_LOG" && info "mooncake.engine 导入 OK" || die "mooncake.engine 导入失败（见 $VERIFY_LOG）"
command -v mooncake_master >/dev/null 2>&1 || die "mooncake_master 未找到"
SO=$(python3 -c "import mooncake, os; print(os.path.join(os.path.dirname(mooncake.__file__), 'libtransfer_engine.so'))")
if run_to 30 ldd "$SO" 2>/dev/null | grep -q "not found"; then
  warn "libtransfer_engine.so 有缺失依赖："
  ldd "$SO" 2>/dev/null | grep "not found" | head -5
else
  info "libtransfer_engine.so 依赖完整"
fi
info "安装完成 ✅"
echo ""
echo "后续（容器内）："
echo "  1) 起 master: mooncake_master -rpc_port 50052 --metrics_port 9004 --eviction_high_watermark_ratio=0.95"
echo "  2) 起 SGLang: 参考 /home/gjs/hicache-l3/qwen/launch_mooncake_tcp.sh（按需改 master 端口）"
echo "  3) 验证:     curl -o /dev/null -w '%{http_code}' http://127.0.0.1:9827/health   # 期望 200"

```