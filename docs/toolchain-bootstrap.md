# Raspberry Pi 5 AArch64 交叉编译工具链自举记录与原理解析

在 x86_64 架构的 Arch Linux 宿主机上从源码自举一套面向 Raspberry Pi 5（Debian 13 Trixie、AArch64）的独立交叉编译工具链，可直接替代临时的 Ubuntu 24.04 Distrobox 容器，并与目标板原生 C 库及内核版本严格对齐。最终产物安装在 `~/toolchains/aarch64-rpi5`，由 `Binutils 2.44`、`Linux 6.12.123` UAPI 头文件、`GCC 14.4.0` 与 `glibc 2.41` 组成，清理临时构建目录后完整工具链占用 `1.8 GiB`，已通过宿主机 `qemu-aarch64` 与 Raspberry Pi 5 真机的 C/C++ 动态与静态链接测试。

## 交叉编译模型与工具链组成

交叉编译涉及三类机器角色：执行工具链构建过程的 `build` 机器、运行已建成编译器的 `host` 机器，以及执行编译产物机器码的 `target` 机器。本次构建中 `build` 与 `host` 均为 x86_64 Arch Linux，`target` 为 `aarch64-linux-gnu`，属于标准的单级交叉编译工具链。命名所用的 Target Triplet 按 `架构-厂商-操作系统-ABI` 规则标识目标平台，AArch64 在指令集设计阶段已统一规定 AAPCS64 过程调用约定并将硬件浮点单元纳入基础架构，其三元组写作 `aarch64-linux-gnu`，无需沿用 32 位 ARM 时代的 `hf` 硬浮点后缀。

一套能够编译完整 Linux 用户空间程序的交叉工具链由四个互相咬合的组件共同构成，缺少任意组件都无法完成从源码到可执行 ELF 文件的完整链路。

| 组件 | 职责 | 关键产物 |
| --- | --- | --- |
| Binutils | 汇编目标架构代码、链接目标文件、查看与裁剪 ELF 结构 | `aarch64-linux-gnu-as`、`ld`、`ar`、`readelf`、`objdump`、`strip` |
| Linux UAPI 头文件 | 向用户空间声明系统调用编号、结构体布局与 `ioctl` 常量 | `$SYSROOT/usr/include/{linux,asm,asm-generic}` |
| GCC | 预处理并编译 C/C++ 源码，调度汇编器与链接器，提供编译器运行时库 | `aarch64-linux-gnu-gcc`、`g++`、`libgcc`、`libstdc++` |
| glibc | 提供标准 C 函数、进程入口启动对象与运行时动态链接器 | `crt1.o`、`crti.o`、`crtn.o`、`libc.so.6`、`ld-linux-aarch64.so.1` |

交叉编译的核心隔离机制依赖 `sysroot`。`sysroot` 是宿主机上的独立目录树，按目标系统的 `/lib`、`/usr/include` 与 `/usr/lib` 层级存放目标架构的头文件与库文件。向 Binutils 和 GCC 传入 `--with-sysroot` 后，编译器与链接器在解析系统头文件和库路径时全部锚定在该目录树内，避免混入宿主机的 x86_64 头文件或共享库导致架构污染。

自举交叉工具链必须按五个顺序阶段推进，根本原因在于 GCC 与 `glibc` 存在双向循环依赖：完整版 GCC 需要目标平台的 `glibc` 头文件与库才能编译支持异常处理和线程的 `libgcc_s.so` 与 `libstdc++.so`，而编译 `glibc` 自身又需要一个已就绪的 AArch64 C 编译器、汇编器、链接器和 Linux UAPI 头文件。拆分构建顺序后，依赖闭环按以下路径解耦：

```mermaid
flowchart LR
    s1["Stage 1: Binutils 2.44"] --> s3["Stage 3: GCC 14.4.0 Pass 1 (仅 C + 静态 libgcc)"]
    s2["Stage 2: Linux 6.12.123 UAPI 头文件"] --> s4["Stage 4: glibc 2.41 (完整目标 C 库)"]
    s3 --> s4
    s4 --> s5["Stage 5: GCC 14.4.0 Pass 2 (完整 C/C++ 与共享运行时库)"]
```

## 宿主机与目标板实测环境

确定源码版本前，先在宿主机与目标板分别采集架构、操作系统、内核及原生工具链版本，使选型建立在实测边界之上。

| 角色 | 实测项目 | 实测值 |
| --- | --- | --- |
| 宿主机 | 操作系统与架构 | Arch Linux (`x86_64`) |
| 宿主机 | 本地编译器与 C 库 | `gcc (GCC) 16.2.1 20260810`、`GNU libc 2.44` |
| 目标板 | 主板与架构 | `Raspberry Pi 5 Model B Rev 1.0` (`aarch64`) |
| 目标板 | 内存页大小 | `getconf PAGESIZE` = `16384` (16 KiB) |
| 目标板 | 操作系统 | `Debian GNU/Linux 13 (trixie)` |
| 目标板 | 当前运行内核 | `Linux 6.18.51-dae+`（自定义内核） |
| 目标板 | 分区与原版镜像 | `/` 为 `/dev/mmcblk0p2` (`ext4`)，`/boot/firmware` 为 `/dev/mmcblk0p1` (`vfat`)，`kernel_2712.img` 为 `9.8 MiB` |
| 目标板 | 原生工具链与 C 库 | `GNU ld 2.44`、`GCC 14.2.0`、`Debian GLIBC 2.41`，动态链接器 `/lib/ld-linux-aarch64.so.1` |

跨主机编译的动态链接程序必须在版本边界内满足两条向下兼容约束：工具链自带的 `glibc` 版本不得高于目标板 `glibc` 版本，以便目标板动态链接器能解析产物声明的所有符号版本节点；工具链导出的 Linux UAPI 头文件版本不得高于实际运行的目标内核版本，避免 `glibc` 发出目标内核尚未支持的系统调用。目标板当前运行 `6.18.51-dae+` 内核，而后续内核裁剪实验（Lab 3）采用 `raspberrypi/linux` 的 `rpi-6.12.y` 分支，选用 `Linux 6.12.123` UAPI 头文件可同时兼容 `6.12.y` 与 `6.18.51-dae+` 两套内核。工具链选用 `Binutils 2.44` 与 `glibc 2.41` 与 Debian 13 目标板精确对齐，编译器选用同属 GCC 14 ABI 系列的最新修正版 `GCC 14.4.0`，兼顾目标板 ABI 一致性与 Arch 宿主机 `GCC 16.2.1` 的编译兼容性。

Arch 宿主机已预装 `base-devel`、`gawk`、`texinfo`、`gmp`、`mpfr`、`libmpc`、`libisl`、`bc`、`bison`、`flex`、`cpio`、`dtc`、`socat`、`qemu-system-aarch64`、`qemu-aarch64`、`libelf`、`ncurses`、`openssl`、`gnutls`、`rsync`、`xz`、`wget`、`curl` 与 `patch`，仅需补充串口与 U-Boot 辅助依赖并配置串口组权限：

```bash
sudo pacman -S --needed picocom swig python-setuptools
sudo usermod -aG uucp "$USER"
```

## 目录布局与源码准备

整套工具链安装在用户家目录 `$HOME/toolchains/aarch64-rpi5` 下，全程以普通用户身份构建，避免修改宿主机的 `/usr` 目录。将 `$SYSROOT` 置于 `$PREFIX/$TARGET/sysroot` 内部后，GCC 与 Binutils 会按相对路径定位 `sysroot`，使安装目录整体具备可迁移性。

AArch64 架构下的上游 GCC 与 `glibc` 默认将 64 位库目录设为 `lib64`，而 Debian 系发行版统一使用 `lib`（动态链接器固定位于 `/lib/ld-linux-aarch64.so.1`）。参考 LFS 的目录统一做法，在 `$SYSROOT` 内预先建立 `lib64 -> lib` 与 `usr/lib64 -> lib` 符号链接，同时修改 `gcc/config/aarch64/t-aarch64-linux` 中的 `mabi.lp64` 目录定义，使编译器与 C 库在单一 `lib` 路径下保持一致，消除链接与 QEMU 加载阶段的路径错位。

以下准备步骤在独立 `bash` 子会话中执行，避免与宿主机 Fish shell 语法冲突。交互式会话中保持默认选项，不开启 `set -eu`，防止提示符钩子脚本引用未定义环境变量时中断终端。

```bash
bash

export TARGET=aarch64-linux-gnu
export PREFIX="$HOME/toolchains/aarch64-rpi5"
export SYSROOT="$PREFIX/$TARGET/sysroot"
export SRC="$HOME/toolchains/src"
export BUILD="$HOME/toolchains/build"
export PATH="$PREFIX/bin:$PATH"

mkdir -p "$PREFIX" "$SYSROOT/usr/lib" "$SYSROOT/lib" "$SRC" "$BUILD"
ln -sfn lib "$SYSROOT/lib64"
ln -sfn lib "$SYSROOT/usr/lib64"

cd "$SRC"
for url in \
  https://mirrors.ustc.edu.cn/gnu/binutils/binutils-2.44.tar.xz \
  https://mirrors.ustc.edu.cn/gnu/gcc/gcc-14.4.0/gcc-14.4.0.tar.xz \
  https://mirrors.ustc.edu.cn/gnu/glibc/glibc-2.41.tar.xz \
  https://mirrors.ustc.edu.cn/kernel.org/linux/kernel/v6.x/linux-6.12.123.tar.xz; do
  curl -fLO "$url"
done

for f in *.tar.xz; do tar -xf "$f"; done

sed -i '/mabi\.lp64=/s/lib64/lib/' "$SRC/gcc-14.4.0/gcc/config/aarch64/t-aarch64-linux"
```

修改完成后核对 `gcc/config/aarch64/t-aarch64-linux`，输出应为 `MULTILIB_OSDIRNAMES = mabi.lp64=../lib$(call if_multiarch,:aarch64$(AARCH_BE)-linux-gnu)`。

## 阶段一：交叉 Binutils

Binutils 负责把汇编指令翻译成 AArch64 机器码并把多个 `.o` 目标文件与库文件链接为 ELF 镜像，必须早于 GCC 构建，使后续 GCC 在配置阶段能找到 `aarch64-linux-gnu-as` 与 `aarch64-linux-gnu-ld`。配置时传入 `--with-sysroot="$SYSROOT"`，让 `ld` 在解析诸如 `libc.so` 链接脚本里的 `/lib/libc.so.6` 等绝对路径时自动拼接 `$SYSROOT` 前缀；传入 `--disable-gprofng` 跳过嵌入式交叉工具链无用的性能分析器，避免与宿主机 `glibc 2.44` 的 C23 泛型宏冲突；传入 `CFLAGS="-O2 -std=gnu17"` 与 `--disable-werror` 消除宿主机 `GCC 16.2.1` 默认 C23 模式带来的旧代码兼容告警。

```bash
rm -rf "$BUILD/binutils" && mkdir -p "$BUILD/binutils" && cd "$BUILD/binutils"
CFLAGS="-O2 -std=gnu17" \
"$SRC/binutils-2.44/configure" \
  --target="$TARGET" \
  --prefix="$PREFIX" \
  --with-sysroot="$SYSROOT" \
  --disable-nls \
  --disable-gprofng \
  --disable-werror
make -j"$(nproc)"
make install
```

安装完成后运行 `aarch64-linux-gnu-ld --version`，确认输出 `GNU ld (GNU Binutils) 2.44`。

## 阶段二：Linux UAPI 头文件

内核源码树中包含大量仅供内核态代码使用的内部数据结构和宏定义，用户态 C 库不能直接引用这些内部头文件。执行内核构建系统的 `headers_install` 目标，会剔除 `__KERNEL__` 保护段并将面向用户空间稳定的系统调用号、结构体与常量导出到 `$SYSROOT/usr/include`。这一步仅导出文本头文件，无需编译内核镜像，也独立于后续 Lab 4/5 构建树外驱动模块所需的完整内核构建树。

```bash
cd "$SRC/linux-6.12.123"
make mrproper
make ARCH=arm64 INSTALL_HDR_PATH="$SYSROOT/usr" headers_install
```

## 阶段三：GCC 一阶段引导

一阶段构建（Pass 1）的目标是产出能够编译 `glibc` 的最小化 C 交叉编译器及静态 `libgcc.a`。此时 `$SYSROOT` 中尚无 `glibc` 的任何头文件与库文件，配置时必须传入 `--with-newlib` 与 `--without-headers`，触发 GCC 内部的 `inhibit_libc` 机制，跳过所有依赖目标 C 库头文件的代码路径；同时通过 `--disable-shared` 与 `--disable-threads` 将原本拆分在 `libgcc_s.so` 与 `libgcc_eh.a` 中的辅助函数合并进静态 `libgcc.a`，避免下一阶段链接 `glibc` 时找不到共享运行库。由于一阶段同时涉及宿主机编译 `cc1` 与交叉编译 `libgcc`，仅通过 `CFLAGS_FOR_BUILD="-O2 -std=gnu17"` 约束宿主机编译器标准，避免把宿主机编译选项泄漏到目标架构构建。

```bash
mkdir -p "$BUILD/gcc-pass1" && cd "$BUILD/gcc-pass1"
CFLAGS_FOR_BUILD="-O2 -std=gnu17" \
"$SRC/gcc-14.4.0/configure" \
  --target="$TARGET" \
  --prefix="$PREFIX" \
  --with-sysroot="$SYSROOT" \
  --with-newlib \
  --without-headers \
  --disable-nls \
  --disable-shared \
  --disable-multilib \
  --disable-threads \
  --disable-libatomic \
  --disable-libgomp \
  --disable-libquadmath \
  --disable-libssp \
  --disable-libvtv \
  --disable-libstdcxx \
  --disable-werror \
  --enable-languages=c
make -j"$(nproc)" all-gcc all-target-libgcc
make install-gcc install-target-libgcc
```

## 阶段四：目标架构 glibc

具备一阶段 `aarch64-linux-gnu-gcc`、Binutils 与 Linux UAPI 头文件后，即可交叉编译面向 AArch64 目标板的 `glibc 2.41`。本阶段最关键的参数区分在于 `--prefix` 与 `DESTDIR`：`--prefix=/usr` 声明库文件在目标板根目录下的逻辑安装位置，`glibc` 据此生成 `libc.so` 链接脚本与动态链接器搜索路径；真正写入宿主机磁盘时通过 `make DESTDIR="$SYSROOT" install` 重定向进 `$SYSROOT`。若误将 `--prefix` 设为 `$SYSROOT/usr`，生成的 `libc.so` 会硬编码宿主机路径，链接时被 `--with-sysroot` 再次拼接导致路径重复失效。配置中同时指定 `--enable-kernel=5.15` 保留宽裕的内核版本兼容余量，并通过 `--libdir=/usr/lib`、`libc_cv_slibdir=/lib` 与 `libc_cv_rtlddir=/lib` 统一库路径与动态链接器位置。

```bash
mkdir -p "$BUILD/glibc" && cd "$BUILD/glibc"
"$SRC/glibc-2.41/configure" \
  --prefix=/usr \
  --libdir=/usr/lib \
  --host="$TARGET" \
  --build="$("$SRC/glibc-2.41/scripts/config.guess")" \
  --with-headers="$SYSROOT/usr/include" \
  --enable-kernel=5.15 \
  --disable-nscd \
  --disable-werror \
  libc_cv_slibdir=/lib \
  libc_cv_rtlddir=/lib
make -j"$(nproc)"
make DESTDIR="$SYSROOT" install
```

安装完成后检查动态链接器文件与 `libc.so` 链接脚本，确认路径全部以 `/lib` 和 `/usr/lib` 开头且不含任何宿主机家目录前缀：

```bash
ls -l "$SYSROOT/lib/ld-linux-aarch64.so.1"
cat "$SYSROOT/usr/lib/libc.so"
```

实测 `libc.so` 内容如下：

```text
/* GNU ld script
   Use the shared library, but some functions are only in
   the static library, so try that secondarily.  */
OUTPUT_FORMAT(elf64-littleaarch64)
GROUP ( /lib/libc.so.6 /usr/lib/libc_nonshared.a  AS_NEEDED ( /lib/ld-linux-aarch64.so.1 ) )
```

## 阶段五：GCC 二阶段完整构建

当 `$SYSROOT` 已具备完整的 Linux UAPI 头文件、`crt*.o` 启动对象与 `glibc 2.41` 后，新建独立的 `gcc-pass2` 目录重新配置并完整编译 GCC。此时编译器探测到目标 C 库已就绪，会自动生成完整的 `limits.h` 头文件，并启用 `--enable-shared`、`--enable-threads=posix` 与 `--enable-languages=c,c++`，编出完整的 `aarch64-linux-gnu-gcc`、`aarch64-linux-gnu-g++` 以及链接至真实 `glibc` 的 `libgcc_s.so.1`、`libstdc++.so.6`、`libatomic.so.1` 与 `libgomp.so.1`。

```bash
mkdir -p "$BUILD/gcc-pass2" && cd "$BUILD/gcc-pass2"
CFLAGS_FOR_BUILD="-O2 -std=gnu17" \
"$SRC/gcc-14.4.0/configure" \
  --target="$TARGET" \
  --prefix="$PREFIX" \
  --with-sysroot="$SYSROOT" \
  --disable-nls \
  --disable-multilib \
  --disable-werror \
  --enable-shared \
  --enable-threads=posix \
  --enable-languages=c,c++
make -j"$(nproc)"
make install
```

## 故障排查实录

1. **Binutils `2.44` 在 Arch `glibc 2.44` 下编译 `gprofng` 报错**
   - 现象：`install-gprofng` 阶段编译 `gprofng/libcollector/iolib.c:898` 失败，提示 `error: expected identifier before '_Generic'`，位置在宏展开 `CALL_UTIL (strstr)`。
   - 原因：`glibc 2.43+` 按 C23 规范将 `<string.h>` 中的 `strstr` 等函数改写为基于 `_Generic` 的 const 传递泛型宏，而 `gprofng` 将 `strstr` 标识符作为结构体成员名拼接，触发宏展开语法冲突。
   - 处理：交叉工具链不使用 `gprofng`，清理 `$BUILD/binutils` 后在配置中追加 `--disable-gprofng` 并重新编译通过。

2. **交互式 Bash 启用 `set -eu` 触发未绑定变量报错**
   - 现象：在交互式终端粘贴 `set -euo pipefail` 后，命令执行完毕返回提示符时出现 `bash: SSH_CONNECTION: 未绑定的变量`。
   - 原因：交互式 shell 的 `PROMPT_COMMAND` 钩子直接读取未设置的 `SSH_CONNECTION` 变量，被 `set -u` 拦截；`set -e` 在交互式终端中同样会因单条命令返回非零状态而关闭整个会话。
   - 处理：交互式调试时执行 `set +eu` 关闭严格模式，仅在非交互式脚本中使用 `set -euo pipefail`。

3. **`qemu-aarch64 -L "$SYSROOT"` 运行动态 C++ 程序报 `libstdc++.so.6` 缺失**
   - 现象：使用 `aarch64-linux-gnu-g++` 链接 `hello.cpp` 成功，但在宿主机执行 `qemu-aarch64 -L "$SYSROOT" ./hello_cpp` 时提示 `libstdc++.so.6: cannot open shared object file`。
   - 原因：GCC 二阶段安装将编译器运行时共享库（`libgcc_s.so.1`、`libstdc++.so.6`、`libatomic.so.1`、`libgomp.so.1`）放置在 `$PREFIX/aarch64-linux-gnu/lib/` 目录，供链接器查找；`qemu-aarch64 -L "$SYSROOT"` 的动态链接器只在 `$SYSROOT/lib` 与 `$SYSROOT/usr/lib` 中检索共享库，因而无法定位上述运行时库。
   - 处理：将带版本号的运行时共享库复制到 `$SYSROOT/usr/lib/`，保持链接期 `.so` 与 `.la` 文件保留在原位。

4. **后续在 Arch 宿主机构建 Linux 内核与 U-Boot 时的 `HOSTCC` 边界**
   - 说明：执行 `make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-` 时，目标板代码由自建的 `GCC 14.4.0` 编译，而 `scripts/kconfig`、`fixdep`、`mkimage` 等宿主机辅助工具仍由 Arch 本地 `/usr/bin/gcc` (`16.2.1`) 编译。遇到旧版辅助代码触发 C23 语法或告警错误时，在 `make` 参数中附加 `HOSTCFLAGS="-std=gnu17"` 即可恢复构建。

## 运行时库同步、环境脚本与构建清理

同步 GCC 运行时共享库至 `$SYSROOT/usr/lib/`，使 `qemu-aarch64 -L "$SYSROOT"` 完整支持动态 C++、原子库与 OpenMP 程序：

```bash
GCC_LIB="$PREFIX/$TARGET/lib"
cp -a "$GCC_LIB"/libgcc_s.so.1 "$SYSROOT/usr/lib/"
cp -a "$GCC_LIB"/libstdc++.so.6 "$GCC_LIB"/libstdc++.so.6.0.33 "$SYSROOT/usr/lib/"
cp -a "$GCC_LIB"/libatomic.so.1* "$SYSROOT/usr/lib/"
cp -a "$GCC_LIB"/libgomp.so.1* "$SYSROOT/usr/lib/"
```

为避免污染宿主机默认 `PATH`，在 `~/toolchains/` 下分别维护 Fish 与 Bash 按需激活脚本，仅在做实验的终端会话中通过 `source` 加载：

- `~/toolchains/env-rpi5.fish`（宿主机 Fish 会话）：
  ```fish
  set -gx RPI5_TOOLCHAIN "$HOME/toolchains/aarch64-rpi5"
  set -gx ARCH arm64
  set -gx CROSS_COMPILE aarch64-linux-gnu-
  set -gx PI akira@<PI_IP>
  fish_add_path --prepend "$RPI5_TOOLCHAIN/bin"
  ```
- `~/toolchains/env-rpi5.sh`（Bash 会话与构建脚本）：
  ```bash
  export RPI5_TOOLCHAIN="$HOME/toolchains/aarch64-rpi5"
  export ARCH=arm64
  export CROSS_COMPILE=aarch64-linux-gnu-
  export PI=akira@<PI_IP>
  export PATH="$RPI5_TOOLCHAIN/bin:$PATH"
  ```

验证通过后删除临时目录 `$HOME/toolchains/build`（`5.6 GiB`）与 `$HOME/toolchains/src`（`3.6 GiB`），共释放 `9.2 GiB` 磁盘空间。清理后 `~/toolchains/` 仅保留 `1.8 GiB` 的 `aarch64-rpi5/` 与两份激活脚本，且再次编译 C/C++ 程序均正常通过，证明安装产物无任何指向临时源码树或构建目录的残留依赖。

## 全链路实测验证

构建与清理完成后，依次验证工具链元信息、ELF 结构、宿主机 QEMU 用户态模拟以及 Raspberry Pi 5 真机运行结果。动态链接可执行文件将 `PT_INTERP` 设为 `/lib/ld-linux-aarch64.so.1`，并在动态段记录 `DT_NEEDED` 共享库名称与 `.gnu.version_r` 符号版本要求，运行时由内核映射动态链接器并从目标板系统库目录加载 `libc.so.6`；静态链接可执行文件将所需 C 库代码直接合并进镜像，体积显著增大，运行时独立于目标板共享库。

| 验证维度 | 实测命令与关键输出 |
| --- | --- |
| 工具链身份 | `aarch64-linux-gnu-gcc -dumpmachine` → `aarch64-linux-gnu`；`-print-sysroot` → `/home/akira/toolchains/aarch64-rpi5/aarch64-linux-gnu/sysroot`；`Thread model: posix` |
| 动态 C ELF (`hello_dyn`) | 体积 `73 KiB`，`ELF 64-bit LSB executable, ARM aarch64`，`interpreter /lib/ld-linux-aarch64.so.1`，`for GNU/Linux 5.15.0`，`NEEDED: [libc.so.6]`，符号需求 `GLIBC_2.17`、`GLIBC_2.34` |
| 静态 C ELF (`hello_static`) | 体积 `2.8 MiB`，`statically linked`，`for GNU/Linux 5.15.0` |
| 宿主机 QEMU 模拟 | `qemu-aarch64 -L "$SYSROOT"` 运行动态 C 与动态 C++ 程序分别输出 `Hello, AArch64 Linux!` 与 `Hello, AArch64 C++!`；`qemu-aarch64` 运行静态 C 程序输出 `Hello, AArch64 Linux!` |
| Raspberry Pi 5 真机实测 | 运行 `hello_dyn`、`hello_static` 均输出 `Hello, AArch64 Linux!`，`ldd` 解析至 `/lib/aarch64-linux-gnu/libc.so.6` 与 `/lib/ld-linux-aarch64.so.1`；运行动态 C++ 程序输出 `Hello, AArch64 C++!`，`ldd` 解析至板载 `libstdc++.so.6`、`libm.so.6`、`libgcc_s.so.1` 与 `libc.so.6` |

完整的工具链版本快照已同步归档至 [configs/toolchain.txt](../configs/toolchain.txt) 与 `~/rpi5-course/logs/toolchain.txt`。
