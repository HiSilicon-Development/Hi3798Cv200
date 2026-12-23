# HiSilicon Hi3798CV200

海思 **Hi3798CV200** 机顶盒芯片的开源 **64 位主线 Linux 6.18.y** 与 **Trusted Firmware-A (BL31)** 适配仓库，面向通用 Debian 12 / 13 ARM64 系统。

- **首次完整线刷包**：[firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest)
- **日常在线升级（APT 软件源）**：[repo](https://github.com/HiSilicon-Development/repo)
- **编解码与媒体加速文档**：[HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0)
- **源码同步与编译**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)
- **交流群**：[1121762879](https://qm.qq.com/q/6nYIaOoW6Q)

快速跳转：[原厂内核与主线适配总表](#原厂内核与主线适配总表) · [显示与 HDR 能力](#显示与-hdr-能力) · [音视频、广播与安全硬件](#音视频广播与安全硬件) · [已适配机型](#已适配机型) · [已知硬件边界](#已知硬件边界)

---

## 芯片概览

Hi3798CV200 是海思面向 4K 超高清机顶盒推出的 64 位四核 Cortex-A53 芯片，内置 Arm Mali-T720 GPU、HDMI 2.0、千兆以太网、USB 3.0 / 2.0、多路 DVB 解复用硬件、独立视频编解码/后处理引擎以及 C51 低功耗待机协处理器。

原厂系统运行在老旧的 32 位 Linux 3.10 / 4.4 内核和闭源 MSP 库（`libhi_msp.so`）上。本项目保留原厂高安 Fastboot，通过开源 **Trusted Firmware-A (BL31)** 切换到 64 位主线 **Linux 6.18.y**，所有显示、音视频、广播、音频、加解密与待机功能均按标准 Linux DRM / V4L2 / ASoC / DVB / Crypto / NVMEM 接口接入，完全脱离闭源中间件。

---

<a id="原厂内核与主线适配总表"></a>
## 一、原厂内核与主线 Linux 6.18.y 适配总表

### 1. 架构对比

| 对比维度 | 原厂 BSP（Linux 3.10 / 4.4） | 本项目主线 Linux 6.18.y |
| --- | --- | --- |
| **运行架构与安全固件** | 32 位 AArch32，闭源安全启动与私有待机流程 | 64 位 AArch64 + 上游开源 **TF-A BL31**（PSCI 1.1 / CVPM / ADVCA SiP） |
| **用户态接口** | 私有 MSP / UNF / MPI / OMX 闭源库 | 纯标准 DRM/KMS、V4L2 Request/M2M、ALSA/ASoC、Linux DVB、Crypto API |
| **内存与零拷贝** | 私有 MMZ 静态预留，空闲无法回给系统 | 标准可复用 CMA + DMA-BUF 零拷贝共享 |
| **音视频工具链** | 绑定原厂定制播放器 | 配套开源 **FFmpeg 9.1**（`v4l2request` / `v4l2m2m` / `hivxescale` / `hivxedei`）与 **Kodi GBM** |

### 2. 全模块硬件适配总表

符号说明：`✅` 已完整适配 · `🟨` 部分支持或受主板/芯片边界限制 · `❌` 硬件不支持或主板未引出。

| 类别 | 硬件模块 / 功能 | 原厂内核方案 | Linux 6.18.y 主线驱动与适配现状 | 状态 |
| --- | --- | --- | --- | :---: |
| **核心与电源** | 四核 Cortex-A53 + 多核启动 | 32 位私有 SMP + 闭源调压 | `cpufreq-dt`（400/600/800/1200/1600 MHz 五档）+ `hi3798cv200-avs` 软件 HPM 闭环调压 + TF-A BL31 PSCI 1.1 | ✅ |
| | 3D GPU（Mali-T720） | 闭源 `mali.ko` | 主线开源 `panfrost` + Mesa 3D，200–675 MHz 六档 OPP，按 `SYSCTRL_SVB` 芯片体质自动分档调压 | ✅ |
| | 温控与看门狗 | 私有温控 / WDT | `hisi_thermal`（80/95°C 降频，120°C 关机保护）、`sp805-wdt` 看门狗 | ✅ |
| | C51 待机与电源键策略 | 闭源 `hi_pmoc` | `hi3798cv200-pm`：支持深睡（STR）与红外唤醒（视主板供电）、电源键短/长按策略、CVPM ABI 3 前向兼容、WoL/CEC sysfs 与 GMAC0 PMT 武装 | ✅ |
| **显示与 HDMI** | VDP 显示引擎 + HDMI 2.0 | 闭源 `hi_vou` / `hi_hdmi` | `histb-vdp` + `histb-hdmi` Atomic DRM/KMS：图形层 `G0` + 双视频层 `V0/V1`（含 `V1` 水平 ZME 缩放）、最高 4K60、CEC、HDCP 1.4/2.2 | ✅ |
| | 10-bit 直扫、HDR 与画质增强 | 闭源 HiHDR / PQ | 支持 `NV12`/`NV15`/`P010`/`HT10`、HDMI HDR10/HLG 透传、VDM+CVM1 6 档硬件色调映射、IPT 空间 GDM 图形叠加、TV-Led DV 隧道、锐化/DCI/ACM 画质调节与 WBC 硬件回写（`NV12`/`NV21`） | ✅ |
| **视频与图像** | 视频硬解（VDH V4R3 + SCD） | 闭源 `hi_vfmw` | `histb-vdec`（硬件表内置，无需外部视频固件）：4K60 HEVC 8/10-bit、4K H.264（含逐行 MVC）、VP9 8-bit、VP8、MPEG-2、AVS/AVS+、VP6、RealVideo 8/9/10 等；详情见 [HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0) | ✅ |
| | 视频硬编（VEDU V1） | 闭源 `hi_venc` | `histb-venc` V4L2 M2M：1080p H.264（CBR/VBR/FixQP、多平面 `NV12M` 及 Packed 4:2:2、按行/按字节多 Slice、8 区 ROI、BT.2020/HLG VUI） | ✅ |
| | 视频后处理（VPSS） | 闭源 `hi_vpss` | `histb-vpss`：线性 4K 与 10-bit（`NV15`/`P010`）、四场硬件去隔行 + MCDI、TNR 降噪、硬件裁剪、水平/垂直翻转与 90/180/270° 旋转 | ✅ |
| | JPEG / PNG 与 2D 加速 | 闭源 `hi_jpgd` / `hi_jpge` / `hi_png` / `hi_tde` | `histb-jpgd`（含 1/2·1/4·1/8 硬件缩图与 5 种直出 RGB/ARGB）、`histb-jpge`（Baseline 硬编）、`histb-png`（1–16-bit 硬解）、`histb-tde`（TDE V1 V4L2 M2M 2D 拷贝与裁剪） | ✅ |
| **音频** | AIAO + 模拟 DAC + HDMI + 光纤 | 闭源 `hi_aiao` | `hi3798cv200-aiao` + `tianlai` + `spdif-tx`：模拟立体声、HDMI I2S、S/PDIF 光纤支持**三路并发播放**，提供三路独立硬件数字音量与 AC-3/DTS 源码透传 | ✅ |
| **广播与智能卡** | DVB-C 调谐器 + 解复用器 | 闭源 `hi_tuner` / `hi_demux` | MxL214 / MxL214C / Hi3130v200+R858 驱动 + `histb-dmx`（物理 TS 口与内存 RAM 口 DMA 注入、多算法硬件解扰及 TF-A KeyLadder SiP） | ✅ |
| | ISO 7816 智能卡（`SCI0`） | 闭源 `hi_sci` | `hi3798cv200-sci`（`/dev/ttySCI0`，支持 T=0 / T=1 协议） | ✅ |
| **加解密与校准** | SYMC_V100 / HASH_V100 | 闭源 `hi_cipher` | `histb-symc-v100`（标准 Linux Crypto API）：AES / DES / 3DES 对称加密与 SHA-1 / SHA-224 / SHA-256 哈希及 HMAC（与 HDMI HDCP 共享复位共存） | ✅ |
| | OTPv200 与真随机数 | 闭源 `hi_otp` | `hi3798mv310-otp`（只读白名单温度校准字，拒绝越界访问）、`histb-rng`（`/dev/hwrng`） | ✅ |
| **存储、网络与外设** | 千兆网口 / eMMC / TF / USB / 红外 | 原厂旧驱动 | 千兆 GMAC1（RTL8211E/F）、eMMC（DDR52 / HS400）、TF 卡槽（部分机型）、USB 2.0 / 3.0 Host、`ir-hix5hd2` 红外、`UART0` 调试串口 | ✅ |
| **未引出外设** | SATA / PCIe | — | 当前适配机型主板均未引出物理接口，设备树不启用 | ❌ |

---

<a id="显示与-hdr-能力"></a>
## 二、显示与 HDR 能力说明

`histb-vdp` + `histb-hdmi` 提供标准 Atomic DRM/KMS 接口（`/dev/dri/cardN`）：

- **多层硬件合成**：1 路图形层 `G0` + 2 路硬件视频叠加层 `V0` / `V1`（支持 `V0` 完整缩放与 `V1` 水平 ZME 缩放），支持硬件回写（WBC，输出 `NV12`/`NV21`）。
- **10-bit 直显**：`V0` 支持线性 `NV12` / `NV15` / `P010` 以及解码原生 `HT10` 瓦片零拷贝直扫。
- **HDR 直通与硬件色调映射**：
  - **接 HDR 电视**：通过 DRM `HDR_OUTPUT_METADATA` 输出 HDMI HDR10 / HLG InfoFrame 与 BT.2020 色彩矩阵，图形层通过 **GDM（IPT 色彩空间）** 自动完成 `SDR→HDR10` / `SDR→HLG` 混合，避免界面与字幕过曝。
  - **接 SDR 显示器**：通过 **VDM + CVM1（HiHDR）** 硬件完成 `HDR10→SDR`、`HLG→SDR` 及 `HDR10↔HLG` 共 6 档硬件色调映射与交叉转换。
  - **TV-Led 杜比视界隧道**：支持 RGB 8-bit tunneling 与硬件元数据注入。
- **画质增强（VDP PQ）**：开放硬件锐化（Sharpen）、动态对比度（DCI）与色彩管理（ACM）DRM 属性。

---

<a id="音视频广播与安全硬件"></a>
## 三、音视频、广播与安全硬件要点

- **媒体加速（HiVXE 2.0）**：完整覆盖 4K 硬解、1080p H.264 硬编、VPSS 4K/10-bit/四场 DEI/MCDI/TNR/旋转裁剪、JPGD 硬件缩图与直出 RGB、PNG 硬解以及 TDE 2D 拷贝裁剪，配套统一 [FFmpeg 9.1](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1)，详细格式表与命令见 [HiVXE 2.0 文档](https://github.com/HiSilicon-Development/HiVXE-2.0)。
- **广电 DVB-C 与多算法硬件解扰**：`histb-dmx` 同时支持板载多路调谐器输入和内存 RAM 口 DMA 注入，支持 CSA2、CSA3、AES（ECB/CBC/IPTV/CISSA）、DES/TDES、SM4 硬件解扰及配合 TF-A 的 KeyLadder（CV200 硬件明文模式不支持 AES-CTR，驱动已安全返回 `-EOPNOTSUPP`）。
- **三路并发音频**：模拟立体声、HDMI I2S 与 S/PDIF 光纤解除单路互斥限制，可同时打开播放并独立调节硬件数字音量。

---

<a id="已适配机型"></a>
## 四、已适配机型

目前支持 **歌华 DVB-IP100x** 系列。各机型主板硬件参数、分区布局、高安启动差异与串口排障请阅读 **[歌华 DVB-IP100x 机型文档](devices/DVB-IP100x.md)**。

| 机型 | 内存 / 闪存 | 板载调谐器（DVB-C） | 板载无线 / TF 卡 | 待机特性 |
| --- | --- | --- | --- | --- |
| [DVB-IP1001](devices/DVB-IP100x.md#dvb-ip1001) | 2 GB / 8 GB eMMC | 四路 MxL214 | 无板载无线 / 无 TF | 支持深睡、红外唤醒 |
| [DVB-IP1002](devices/DVB-IP100x.md#dvb-ip1002) | 2 GB / 8 GB eMMC | 四路 MxL214C | RTL8192EU / 有 TF | 支持深睡、红外唤醒 |
| [DVB-IP1004（MxL214）](devices/DVB-IP100x.md#dvb-ip1004) | 2 GB / 8 GB eMMC | 四路 MxL214 | MT7662T / 有 TF | 支持深睡、红外唤醒 |
| [DVB-IP1004（R858）](devices/DVB-IP100x.md#dvb-ip1004) | 2 GB / 4 GB eMMC | 双路 Hi3130v200 + R858 | RTL8192EU / 有 TF | 主板待机断内存电，不支持深睡；支持长按关机与红外冷开机 |
| [DVB-IP1006](devices/DVB-IP100x.md#dvb-ip1006) | 2 GB / 8 GB eMMC | 四路 MxL214C | 无板载无线 / 无 TF | 支持深睡、红外唤醒 |

> **选包提示**：DVB-IP1004 存在 **MxL214** 与 **Hi3130+R858** 两种主板射频方案，刷机和安装内核前请先核对主板芯片。

---

<a id="已知硬件边界"></a>
## 五、已知硬件边界

- **无 AVS2 / VP9 10-bit / HEVC 编码硬件**：VDH V4R3 硬件不含 AVS2 与 VP9 Profile 2，VEDU V1 仅支持 H.264 编码。
- **高安（SCS）一级引导不可替换**：芯片出厂已熔断安全启动熔丝，必须保留各机型原厂签名 Fastboot；1001/1006 的 `bootargs` 强制验签不可修改。
- **SATA / PCIe 未引出**：当前适配机型主板无对应物理接口。

---

## 刷机与升级

- **首次刷机**：前往 [firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest) 下载对应机型的 HiTool 线刷包（会清空原系统数据，请提前备份）。
- **已有系统升级**：参考 [repo](https://github.com/HiSilicon-Development/repo) 接入官方 APT 软件源，直接执行 `sudo apt update && sudo apt upgrade` 无损更新。

---

## 相关仓库

- **内核与底层**：[linux-6.18.y](https://github.com/HiSilicon-Development/linux-6.18.y) · [trusted-firmware-a](https://github.com/HiSilicon-Development/trusted-firmware-a) · [FFmpeg（9.1 分支）](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1)
- **构建与发布**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build) · [firmware](https://github.com/HiSilicon-Development/firmware) · [repo](https://github.com/HiSilicon-Development/repo)
- **媒体文档**：[HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0)
- **其他 SoC 文档**：[Hi3798MV310](https://github.com/HiSilicon-Development/Hi3798Mv310) · [GK6323V100C](https://github.com/HiSilicon-Development/GK6323V100C) · [MSO9385](https://github.com/HiSilicon-Development/MSO9385)

---

## 免责声明

本项目仅供个人技术研究、学习与开源交流使用，不含任何商业用途或条件接收解密软件。底层刷机存在变砖风险，使用前请自行备份原机关键分区，并自行承担操作风险与法律责任。
