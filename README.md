# Raspberry Pi 5 嵌入式 ARM64 Linux 实验记录

本仓库用于归档 Raspberry Pi 5 嵌入式 ARM64 Linux 系统与驱动实验的自研源码、自举交叉工具链文档、内核与设备树配置、构建版本记录及实测日志，作为可复现的工程记录与作品集。全部构建工作在独立的 `~/rpi5-course` 工作区与 `~/toolchains/aarch64-rpi5` 工具链目录中完成，本仓库仅纳入经核验的文本源码、配置文件、版本哈希和脱敏日志，排除上游内核或 U-Boot 源码树与二进制镜像。

## 环境基线

宿主机运行 x86_64 架构的 Arch Linux，采用在宿主机从源码自举构建的独立 `aarch64-linux-gnu` 交叉编译工具链，版本与目标板 Debian 13 Trixie 及课程 `rpi-6.12.y` 内核严格对齐，详见 [docs/setup.md](docs/setup.md)、[docs/toolchain-bootstrap.md](docs/toolchain-bootstrap.md) 与 [configs/toolchain.txt](configs/toolchain.txt)。

| 项目 | 当前记录 |
| --- | --- |
| 宿主机系统 | Arch Linux (`x86_64`，本地 `GCC 16.2.1` / `glibc 2.44`) |
| 交叉编译工具链 | 自举构建 `aarch64-linux-gnu-gcc 14.4.0` + `Binutils 2.44` + `glibc 2.41` + `Linux 6.12.123` UAPI |
| 工具链安装路径 | `~/toolchains/aarch64-rpi5`（含自包含 `sysroot`，实占 `1.8 GiB`） |
| 目标硬件 | `Raspberry Pi 5 Model B Rev 1.0`（BCM2712 ARM64，`PAGESIZE=16384`） |
| 目标系统与当前内核 | `Debian GNU/Linux 13 (trixie)`、`Debian GLIBC 2.41`、当前内核 `6.18.51-dae+` |
| U-Boot 版本 | 计划采用 `v2026.04`（待 Lab 2 检出后记录 commit） |
| Linux 内核版本 | 计划采用 `raspberrypi/linux` 的 `rpi-6.12.y` 分支（待 Lab 3 检出后记录 commit） |

## 目录结构

| 路径 | 用途 |
| --- | --- |
| `docs/setup.md` | 宿主机环境、工具链校验与目标板硬件基线及单卡恢复记录 |
| `docs/toolchain-bootstrap.md` | AArch64 交叉工具链 LFS 风格五阶段自举实录、交叉编译原理与排障说明 |
| `docs/results/` | 各实验实测输出、配置差异对比、启动测量统计与故障排查记录 |
| `configs/` | 工具链版本记录、`lab3_defconfig`、设备树源码与上游 commit 哈希 |
| `labs/lab1/` | 交叉编译 ELF 对照与 UART 原始模式回环源码 |
| `labs/lab4/` | 环形缓冲区字符设备驱动源码与 `Makefile` |
| `labs/lab5/` | RP1 GPIO 设备树覆盖层与 `platform` 驱动源码 |
| `scripts/` | 可复用的构建、部署与测量脚本 |

## 实验进度

| 实验 | 主题 | 状态 |
| --- | --- | --- |
| Lab 0 | 宿主机自举交叉工具链、目标板核验与单卡恢复基线 | 进行中（已完成自举工具链与目标板实测，待完成配置备份与恢复演练） |
| Lab 1 | AArch64 动/静态 ELF 对照与 UART 原始模式回环 | 待开始 |
| Lab 2 | U-Boot `v2026.04` 链式引导与 `booti` 手工启动 | 待开始 |
| Lab 3 | `rpi-6.12.y` 内核编译裁剪与 5 次启动量化测量 | 待开始 |
| Lab 4 | `my_ringbuf.ko` 树外字符设备驱动与并发验证 | 待开始 |
| Lab 5 | RP1 GPIO17 设备树覆盖层与 `platform` 驱动 | 待开始 |
