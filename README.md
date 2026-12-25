# Raspberry Pi 5 嵌入式 ARM64 Linux 实验记录

本仓库用于归档 Raspberry Pi 5 嵌入式 ARM64 Linux 系统与驱动实验的自研源码、内核与设备树配置、构建版本记录及实测日志，作为可复现的工程记录与作品集。全部构建工作在独立的 `~/rpi5-course` 工作区中完成，本仓库仅纳入经核验的文本源码、配置文件、版本哈希和脱敏日志，排除上游内核或 U-Boot 源码树与二进制镜像。

## 环境基线

宿主机运行 x86_64 架构的 Arch Linux，交叉编译与模拟验证统一在名为 `rpi5-ubuntu24` 的 Ubuntu 24.04.5 LTS Distrobox 容器内执行，以保持与课程基线一致的编译器及 `glibc` 版本。目标硬件、操作系统版本及上游源码 commit 哈希随实验推进逐项补录，详见 [docs/setup.md](docs/setup.md) 与 [configs/toolchain.txt](configs/toolchain.txt)。

| 项目 | 当前记录 |
| --- | --- |
| 宿主机系统 | Arch Linux (x86_64) |
| 构建容器 | Distrobox `rpi5-ubuntu24`（`quay.io/toolbx/ubuntu-toolbox:24.04`，Ubuntu 24.04.5 LTS） |
| 交叉工具链 | `aarch64-linux-gnu-gcc (Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0` |
| 目标 C 库头文件 | `libc6-dev-arm64-cross 2.39` |
| 目标平台 | Raspberry Pi 5（BCM2712 ARM64，目标板系统信息待 Lab 0 实测补录） |
| U-Boot 版本 | 计划采用 `v2026.04`（待 Lab 2 检出后记录 commit） |
| Linux 内核版本 | 计划采用 `raspberrypi/linux` 的 `rpi-6.12.y` 分支（待 Lab 3 检出后记录 commit） |

## 目录结构

| 路径 | 用途 |
| --- | --- |
| `docs/setup.md` | 宿主机、Distrobox 容器与目标板环境搭建及恢复基线记录 |
| `docs/results/` | 各实验实测输出、配置差异对比、启动测量统计与故障排查记录 |
| `configs/` | 工具链版本记录、`lab3_defconfig`、设备树源码与上游 commit 哈希 |
| `labs/lab1/` | 交叉编译 ELF 对照与 UART 原始模式回环源码 |
| `labs/lab4/` | 环形缓冲区字符设备驱动源码与 `Makefile` |
| `labs/lab5/` | RP1 GPIO 设备树覆盖层与 `platform` 驱动源码 |
| `scripts/` | 可复用的构建、部署与测量脚本 |

## 实验进度

| 实验 | 主题 | 状态 |
| --- | --- | --- |
| Lab 0 | 宿主机交叉环境、系统刷写与单卡恢复基线 | 进行中（已完成容器与工具链配置） |
| Lab 1 | AArch64 动/静态 ELF 对照与 UART 原始模式回环 | 待开始 |
| Lab 2 | U-Boot `v2026.04` 链式引导与 `booti` 手工启动 | 待开始 |
| Lab 3 | `rpi-6.12.y` 内核编译裁剪与 5 次启动量化测量 | 待开始 |
| Lab 4 | `my_ringbuf.ko` 树外字符设备驱动与并发验证 | 待开始 |
| Lab 5 | RP1 GPIO17 设备树覆盖层与 `platform` 驱动 | 待开始 |
