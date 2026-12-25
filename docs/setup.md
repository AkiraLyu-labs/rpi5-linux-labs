# 实验环境与基线配置

全部交叉编译与模拟实验直接在 x86_64 架构的 Arch Linux 宿主机上完成，使用自举构建的独立 AArch64 交叉编译工具链 `~/toolchains/aarch64-rpi5`，替代早期临时配置的 Ubuntu 24.04 Distrobox 容器。日常编译产物、上游源码树与原版系统镜像存放在 `~/rpi5-course`，通过验收的文本源码、配置与脱敏日志归档至本仓库。

## 宿主机与工具链配置

宿主机运行 x86_64 架构 Arch Linux，本地编译器为 `gcc (GCC) 16.2.1 20260810`，本地 C 库为 `GNU libc 2.44`。交叉工具链按五阶段 LFS 方式从源码自举至独立目录 `~/toolchains/aarch64-rpi5`，与宿主机系统目录隔离，包含 `Binutils 2.44`、`Linux 6.12.123` UAPI 头文件、`GCC 14.4.0` 与 `glibc 2.41`，完整的构建过程、原理说明与排障记录见 [docs/toolchain-bootstrap.md](toolchain-bootstrap.md)。构建完成后已清理 `9.2 GiB` 临时源码与构建目录，保留的工具链本体占用 `1.8 GiB`，并将 GCC 运行时共享库（`libgcc_s.so.1`、`libstdc++.so.6`、`libatomic.so.1`、`libgomp.so.1`）同步至 `$SYSROOT/usr/lib/` 以支持 `qemu-aarch64` 运行动态 C++ 程序。

宿主机除工具链外，还需具备内核、U-Boot、设备树、串口与模拟工具。本机已安装 `base-devel`、`dtc`、`socat`、`qemu-system-aarch64`、`qemu-aarch64`、`rpi-imager`、`bc`、`bison`、`flex`、`cpio`、`libelf`、`ncurses`、`openssl`、`gnutls`、`rsync`、`xz`、`gawk`、`texinfo`、`gmp`、`mpfr`、`libmpc` 与 `libisl`，串口终端与 U-Boot 辅助依赖通过以下命令补齐：

```bash
sudo pacman -S --needed picocom swig python-setuptools
```

日常做实验时在终端按需加载激活脚本，避免修改宿主机全局 `PATH`：

1. Fish 会话激活环境：
   ```fish
   source ~/toolchains/env-rpi5.fish
   cd ~/rpi5-course
   ```
2. Bash 会话激活环境：
   ```bash
   source ~/toolchains/env-rpi5.sh
   cd ~/rpi5-course
   ```

在 Arch 宿主机上构建 U-Boot 或 Linux 内核时，目标架构代码由自建的 `aarch64-linux-gnu-gcc 14.4.0` 编译，宿主机辅助工具（如 `kconfig`、`fixdep`、`mkimage`）调用本地 `/usr/bin/gcc` (`16.2.1`)。遇到旧版辅助代码因 C23 默认标准报错时，在 `make` 命令中追加 `HOSTCFLAGS="-std=gnu17"`。

## 工具链校验

实测 `aarch64-linux-gnu-gcc -dumpmachine` 输出 `aarch64-linux-gnu`，`-print-sysroot` 指向 `/home/akira/toolchains/aarch64-rpi5/aarch64-linux-gnu/sysroot`，版本快照已归档至 [configs/toolchain.txt](../configs/toolchain.txt) 与 `~/rpi5-course/logs/toolchain.txt`。使用该工具链分别编译动态与静态 C 程序（Lab 1 的 `hello.c`）以及动态 C++ 测试程序，产物在宿主机 `qemu-aarch64 -L "$SYSROOT"` 与 Raspberry Pi 5 真机上均正常执行，真机 `ldd` 正确解析至 `/lib/aarch64-linux-gnu/libc.so.6`、`/lib/aarch64-linux-gnu/libstdc++.so.6` 与 `/lib/ld-linux-aarch64.so.1`。

## 串口访问权限

Arch Linux 下接入 USB–TTL 串口适配器后，`/dev/ttyUSB*` 设备节点通常归属 `uucp` 用户组。在宿主机执行以下命令并重新登录后，普通用户即可直接运行 `picocom` 访问调试串口：

```bash
sudo usermod -aG uucp "$USER"
```

## 目标板硬件基线与单卡恢复

通过 SSH 实测目标板硬件、分区与系统基线如下：

| 项目 | 实测结果 |
| --- | --- |
| 主板型号 | `Raspberry Pi 5 Model B Rev 1.0` (`aarch64`) |
| 操作系统 | `Debian GNU/Linux 13 (trixie)` |
| 内存页大小 | `getconf PAGESIZE` = `16384` (16 KiB) |
| 系统 C 库与动态链接器 | `Debian GLIBC 2.41`，`/lib/ld-linux-aarch64.so.1` |
| 原生工具链参考 | `GCC 14.2.0`、`GNU ld 2.44` |
| 当前运行内核 | `Linux 6.18.51-dae+`（`/boot/firmware/kernel_2712.img` 为 `9.8 MiB`） |
| 分区挂载 | `/` 挂载于 `/dev/mmcblk0p2` (`ext4`)，`/boot/firmware` 挂载于 `/dev/mmcblk0p1` (`vfat`) |

目标板当前运行的 `6.18.51-dae+` 为定制内核，进入 Lab 2 与 Lab 3 之前必须先完成 Lab 0 Exercise 3–4 的基线备份与离线恢复演练：在目标板与宿主机 `~/rpi5-course/backup/` 同步保存原始 `config.txt`、`cmdline.txt`、`kernel_2712.img` 及 SHA-256 校验和，确保实验全程保持原版内核镜像、原版 DTB、`overlays/` 与 `/lib/modules` 对应目录不变。原始备份文件存放在 `~/rpi5-course/backup/`，不提交至本仓库。
