# 实验环境与基线配置

全部交叉编译与模拟实验均在 Arch Linux 宿主机上的 Ubuntu 24.04.5 LTS Distrobox 容器 `rpi5-ubuntu24` 内执行，以规避滚动发行版工具链与目标板 `glibc` 版本跨度过大的问题。容器与宿主机共享 `$HOME` 目录，日常构建产物、上游源码树与原版系统镜像存放在 `~/rpi5-course`，通过验收的文本源码、配置与脱敏日志归档至本仓库。

## 宿主机与容器配置

宿主机运行 x86_64 架构 Arch Linux，使用 `podman` 作为底层容器引擎，通过 `distrobox 1.8.2.5` 创建名为 `rpi5-ubuntu24` 的无根容器，基础镜像为 `quay.io/toolbx/ubuntu-toolbox:24.04`。创建完成后将容器内 `/etc/apt/sources.list.d/ubuntu.sources` 的软件源切换至 `https://mirrors.ustc.edu.cn/ubuntu/`（原始配置备份于容器内 `/root/ubuntu.sources.orig`），以保证依赖安装速度与稳定性。由于宿主机登录 shell 为 Fish 4.10.0 而容器自带 Fish 3.7.0，且宿主机 Fish 配置中含仅在宿主机安装的工具别名，已将容器内用户 `akira` 的登录 shell 调整为 `/bin/bash`，使 `distrobox enter rpi5-ubuntu24` 启动后可直接兼容 POSIX 与 Bash 实验命令。

容器内已安装课程所需的交叉编译工具链、内核与 U-Boot 构建依赖及模拟与串口工具，包括 `crossbuild-essential-arm64`、`build-essential`、`device-tree-compiler`、`qemu-system-arm`、`qemu-user`、`picocom`、`minicom`、`socat`、`kmod`、`openssh-client`、`git`、`make`、`bc`、`bison`、`flex`、`swig`、`libssl-dev`、`libncurses-dev`、`libelf-dev`、`libgnutls28-dev`、`uuid-dev`、`pkg-config`、`python3-dev`、`python3-setuptools`、`rsync`、`file`、`cpio`、`xz-utils`、`wget`、`unzip`、`patch`、`bzip2`、`nano` 与 `ca-certificates`。

日常进入容器与切换工作区的命令如下：

1. 启动并进入构建容器：
   ```bash
   distrobox enter rpi5-ubuntu24
   ```
2. 切换至实验构建目录：
   ```bash
   cd ~/rpi5-course
   ```

## 工具链校验

容器内实测 `aarch64-linux-gnu-gcc -dumpmachine` 输出为 `aarch64-linux-gnu`，完整版本输出已同步保存至 `~/rpi5-course/logs/toolchain.txt` 与本仓库的 [configs/toolchain.txt](../configs/toolchain.txt)，编译器版本为 `aarch64-linux-gnu-gcc (Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0`，配套交叉 C 库为 `libc6-dev-arm64-cross 2.39`。已使用 Lab 1 的 `hello.c` 在临时目录验证动态链接与静态链接两种 AArch64 ELF 构建流程，并通过 `qemu-aarch64 -L /usr/aarch64-linux-gnu` 与 `qemu-aarch64` 确认两者均正常输出 `Hello, AArch64 Linux!`。

## 串口访问权限

在 Arch Linux 上接入 USB–TTL 串口适配器后，串口设备节点通常归属 `uucp` 用户组。由于无根容器内的 `sudo` 无法提升对宿主机设备节点的访问权限，如需在容器内直接运行 `picocom` 访问 `/dev/ttyUSB0`，需在 Arch 宿主机执行 `sudo usermod -aG uucp akira` 并重新登录生效，或在宿主机终端直接使用具备相应权限的串口工具。

## 目标板基线与单卡恢复

目标板系统刷写、SSH 连接核验、16 KiB 内存页检查（`getconf PAGESIZE`）、原版 `kernel_2712.img` SHA-256 校验和及 FAT32/ext4 离线恢复演练完成后，在此补充实测记录与脱敏输出。单卡实验全程保持原版 `/boot/firmware/kernel_2712.img`、原版 DTB、`overlays/` 与 `/lib/modules` 对应目录不变，原始备份存放在 `~/rpi5-course/backup/`，不提交至本仓库。
