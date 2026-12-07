# HiSilicon Hi3798CV200

海思 **Hi3798CV200** 机顶盒 SoC 的 **AArch64 Linux 6.18.y** + **Trusted Firmware-A (BL31)** 开源适配项目，面向通用 Debian 12 / 13 ARM64 系统（原 6.12.y 分支已归档停止维护）。

- **固件与内核更新包**：[Releases](https://github.com/HiSilicon-Development/firmware/releases/tag/kernel)
- **源码同步与编译**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)
- **交流企鹅群**：[1121762879](https://qm.qq.com/q/6nYIaOoW6Q)

---

## SoC 硬件概览

Hi3798CV200 是海思面向 4K 超高清机顶盒的 64 位 ARMv8-A SoC。本项目保留原厂高安 Fastboot，通过 AArch32 跳板进入上游 **Trusted Firmware-A BL31**（PSCI 1.1 / CVPM-2 / ADVCA SiP），启动标准 64 位 Linux 6.18.y 内核，脱离闭源 MSP 中间件并完整接入主线开源子系统：

| 模块 | 硬件规格与 Linux 6.18.y 实现 |
| --- | --- |
| **CPU 与 EL3** | 四核 Arm Cortex-A53（最高 1.6 GHz），支持 DVFS、软件 AVS/HPM 调压与温控降频；TF-A BL31 提供 PSCI 1.1、CVPM-2 与 ADVCA SiP (`0xc200a001`) |
| **GPU** | Arm Mali-T720（200–675 MHz，按 SVB 分档调压），Linux 主线 `Panfrost` + Mesa 3D |
| **显示与 HDMI** | 片内 VDP（`histb-vdp` 图形层 + 硬件视频叠加层）+ HDMI 2.0（最高 4K60、CEC、HDCP 1.4/2.2） |
| **媒体加速** | HiVXE 2.0（标准 V4L2 Request / M2M）：视频硬解、H.264 硬编、JPEG 硬编解、四场硬件去隔行（VPSS/DEI） |
| **网络与存储** | 千兆以太网（GMAC1 + RTL8211E/F）、8-bit eMMC、TF 卡槽（部分机型）、USB 2.0 / 3.0 |
| **广播与外设** | 多路 DVB-C（MxL214 系列 / Hi3130v200+R858）、`histb-dmx` 32 槽 CSA2/KeyLadder 解复用、模拟/HDMI/S/PDIF 音频、ISO 7816 智能卡（`SCI0`）、红外接收 |

---

## 支持机型

目前适配 **歌华 DVB-IP100x** 系列（详细硬件差异、启动与分区布局、刷机与排障见 **[DVB-IP100x 支持机型文档](devices/DVB-IP100x.md)**）：

| 机型 | 板载 DVB-C 前端 | 内核容器与目标槽位 | 休眠与遥控器电源键行为 |
| --- | --- | --- | --- |
| [DVB-IP1001](devices/DVB-IP100x.md#dvb-ip1001) | 四路 MxL214 | `trustedcore.img`（`p4` / 10 MiB） | 短按深睡，长按 5 秒关机 |
| [DVB-IP1002](devices/DVB-IP100x.md#dvb-ip1002) | 四路 MxL214C | `kernel.p4.img`（`p4` / 16 MiB） | 短按深睡，长按 5 秒关机 |
| [DVB-IP1004（MxL214）](devices/DVB-IP100x.md#dvb-ip1004) | 四路 MxL214 | `recovery.img`（`p3` / 11 MiB） | 支持深睡与红外唤醒，长按 5 秒关机 |
| [DVB-IP1004（R858）](devices/DVB-IP100x.md#dvb-ip1004) | 双路 Hi3130v200 + R858 | `recovery.img`（`p3` / 11 MiB） | 主板待机断电不保 DDR4，禁用 STR；短按无动作，长按 5 秒软关机，红外冷启开机 |
| [DVB-IP1006](devices/DVB-IP100x.md#dvb-ip1006) | 四路 MxL214C | `trustedcore.img`（`p4` / 10 MiB） | 支持深睡与红外唤醒，长按 5 秒关机 |

> 刷机或升级前请核对机身型号；**DVB-IP1004 存在 MxL214 与 Hi3130+R858 两种射频硬件**，请按主板芯片选择对应版本。

---

## 快速安装与升级

### 已有系统在线升级内核
1. 在 [Releases](https://github.com/HiSilicon-Development/firmware/releases/tag/kernel) 下载与本机型号（及 1004 射频版本）匹配的 `update-*.tar.gz` 并核对 `SHA256SUMS`。
2. 解压后先执行预检：`sudo sh update.sh --check`。
3. 预检通过后执行安装：`sudo sh update.sh`，完成后重启生效。

### 首次安装（HiTool 全量刷机）
1. 选择对应机型与射频版本的 `full.xml`、`bootargs`、内核容器与 `rootfs.img`。
2. 在 HiTool 首选项中**关闭“启动自动更新 bootargs 中分区表信息”**，防止破坏分区表。
3. 保持 `deviceinfo` / `hwconfig` 分区**不勾选**，保留本机原厂 MAC 与序列号。

---

## 相关仓库

- [linux-6.18.y](https://github.com/HiSilicon-Development/linux-6.18.y)：统一 6.18.y 内核源码树
- [trusted-firmware-a](https://github.com/HiSilicon-Development/trusted-firmware-a)：上游 TF-A `plat/hisilicon/dvbip` EL3 平台代码
- [manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)：源码同步清单与自动化构建脚本
- [HiVXE-2.0](https://github.com/HiSilicon-Development/HiVXE-2.0) · [extra](https://github.com/HiSilicon-Development/extra)：硬件编解码说明、FFmpeg 9.1 与扩展工具
- 同组织其他平台：[MSO9385](https://github.com/HiSilicon-Development/MSO9385) · [GK6323V100C](https://github.com/HiSilicon-Development/GK6323V100C)

---

## 免责声明

本项目仅供个人技术研究、学习与交流使用，不涉及任何商业用途，亦不包含任何流媒体或条件接收（CA）解密软件。刷机涉及底层存储操作存在变砖风险，使用本项目即代表您自行承担全部操作与法律责任。
