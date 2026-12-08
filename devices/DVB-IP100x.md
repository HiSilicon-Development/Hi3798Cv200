# 歌华 DVB-IP100x（Hi3798CV200）机型文档

本文档汇总歌华 **DVB-IP1001 / 1002 / 1004 / 1006** 在 **Linux 6.18.y + Trusted Firmware-A (BL31) + 通用 Debian 13 ARM64** 下的硬件差异、启动与内存布局、子系统特性、eMMC 分区表、运行时固件清单与串口排障参考。

返回 SoC 概览：[README.md](../README.md)

---

## 1. 机型硬件差异矩阵

四款机型均配备 **Hi3798CV200（高安版）+ 2 GiB DDR + 千兆网口（GMAC1 / MDIO 3）+ USB 2.0/3.0 + HDMI 2.0 + 模拟/S/PDIF 音频 + `SCI0` + 红外**，板级差异如下：

| 机型 | 存储与 TF | 板载 DVB-C 前端与 TS 总线 | 网口 PHY | 板载无线 / 声卡 / SCI0 | DTB 与启动容器 |
| --- | --- | --- | --- | --- | --- |
| **DVB-IP1001** | 8 GB DDR52 eMMC；无 TF | 四路 MxL214（`i2c1@8b11000` / `0x50`，GPIO7_4 复位）；`serial-nosync`，共用 `TSI2_CLK`，16-block 队列 | RTL8211E (`rgmii-id`) | 外置 USB 无线；`DVBIP-1001`；SCI0 低有效 VCC/CD | `hi3798cv200-dvbip-1001.dtb`<br>`trustedcore.img`（10 MiB） |
| **DVB-IP1002** | 8 GB HS400 eMMC；有 TF (`sd0`) | 四路 MxL214C（`i2c1@8b11000` / `0x50`，GPIO7_4 复位）；`serial-nosync`，共用 `TSI2_CLK`，32-block + 硬件 PID 过滤 | RTL8211F (`rgmii-id`，LED 驱动) | 板载 RTL8192EU (`0bda:818b`)；`DVBIP-1002`；SCI0 低有效 VCC / 高有效 CD | `hi3798cv200-dvbip-1002.dtb`<br>`kernel.p4.img`（16 MiB） |
| **DVB-IP1004（MxL214）** | 8 GB HS400 eMMC；有 TF (`sd0`) | 四路 MxL214（`i2c2@8b12000` / `0x50`，GPIO8_3 复位）；`serial-nosync-novalid`，独立时钟，32-block + 硬件 PID 过滤 | RTL8211E (`rgmii-id`) | 板载 MT7662T (`0e8d:76a0`)；`DVBIP-1004`（GPIO9_0 静音）；SCI0 低有效 VCC/CD | `hi3798cv200-dvbip-1004-mxl214.dtb`<br>`recovery.img`（11 MiB） |
| **DVB-IP1004（R858）** | 4 GB HS400 eMMC；有 TF (`sd0`) | 双路 Hi3130v200（`i2c2`/`i2c1` `0x50`）+ 双路 R858（独立 `i2c3@8b13000` `0x0a`/`0x1a`）；`serial-nosync` 交叉接 TSI1/0 | RTL8211E (`rgmii-id`) | 板载 RTL8192EU (`0bda:818b`)；`DVBIP-1004`（GPIO9_0 静音）；SCI0 开漏 VCC | `hi3798cv200-dvbip-1004-r858.dtb`<br>`recovery.img`（11 MiB） |
| **DVB-IP1006** | 8 GB HS400 eMMC；无 TF | 四路 MxL214C（`i2c1@8b11000` / `0x50`，`force-polling`，GPIO9_7 复位）；`serial-nosync`，共用 `TSI2_CLK`，32-block + 硬件 PID 过滤 | RTL8211E (`rgmii` + strap delays) | 外置 USB 无线；`DVBIP-1006`（AIAO `tx-channel=3`）；SCI0 高有效 VCC/CD | `hi3798cv200-dvbip-1006.dtb`<br>`trustedcore.img`（10 MiB） |

---

## 2. 启动架构与内存布局

所有机型保留原厂高安 AArch32 Fastboot，内核容器内置 gzip 压缩的 legacy `uImage`（`IH_ARCH_ARM`，加载/入口 `0x12000000`），按以下链路启动 64 位系统：

```text
原厂 AArch32 Fastboot
  -> 解压 AArch32 Bundle 至 0x12000000（保持 CPU1–3 复位）
  -> 搬运 Image (0x02000000) / DTB (0x10000000) / TF-A BL31 (0x11000000) 并触发 AArch64 热复位
  -> Trusted Firmware-A BL31 (EL3, plat/hisilicon/dvbip)
       |-- 开放非安全红外寄存器访问 (0xf8a80010 = 0xfff9ffff) 与 GICv2 Group 1 移交
       |-- DVB-IP1002 预归一化 APLL 1596 -> 1200 MHz (DVBIP_PRE_SMP_APLL_1200=1)
       |-- 注册 PSCI 1.1 + 统一 SiP 服务：CVPM-2 (0xc2003798) 与 ADVCA KeyLadder (0xc200a001)
  -> ERET 至 Non-Secure EL2h (x0 = 0x10000000, PC = 0x02000000) 启动 Linux 6.18.y
```

### 运行期保留内存（`hi3798cv200-dvbip-common.dtsi`）

| 节点 | 物理地址范围 | 大小与属性 | 用途 |
| --- | --- | --- | --- |
| `smp-firmware@11000000` | `0x11000000..0x1103ffff` | 256 KiB，`no-map` | TF-A BL31 驻留代码、数据、各核栈与 CVPM 状态（实测 ELF 约 96 KiB） |
| `decoder-capture@12000000` | `0x12000000..0x1bffffff` | 160 MiB，`reusable` CMA | 启动后回收跳板区，供 VDEC/VPSS 线性输出帧缓冲共享 |
| `vdec-pool@20000000` | `0x20000000..0x2effffff` | 240 MiB，`no-map` | VDH 硬件解码参考面、PMV 与消息描述符专用池 |
| `linux,cma` | `0x30000000..0x3fffffff` 内 | 192 MiB，`reusable` CMA | DRM/KMS（`histb-vdp`）及通用连续物理内存 |
| `venc-pool@3c000000` | `0x3c000000..0x3fffffff` | 64 MiB，`no-map` | H.264 VENC 重建面与工作缓冲专用池 |

> 外设总线 `/soc@f0000000` 配置 1 GiB `dma-ranges`；GPU 节点 `/gpu@f9200000` 位于根节点并具备 40-bit MMU，可直接访问全部 2 GiB 物理内存。

### 高安（SCS / OTP）硬件边界与分机型启动差异

DVB-IP100x 系列芯片在出厂阶段均已熔断一次性可编程熔丝（OTP），硬件层面的安全启动边界不可逆，因此所有机型均**原样保留本机原厂一级引导程序**，且不同机型间不可混刷一级引导镜像。基于 1001 与 1004 实机只读状态核查，核心硬件与启动策略差异如下：

| 特性维度 | DVB-IP1001 / 1006 | DVB-IP1002 | DVB-IP1004（MxL214 / R858） |
| --- | --- | --- | --- |
| **高安芯片标识与 SCS** | 已熔断锁定（永新视博 CA，`SCS` 启用，关键锁位已锁定） | 高安一级引导 | 已熔断锁定（永新视博 CA，`SCS` 与 `bload_dec_en` 均启用并锁定） |
| **机型市场 ID（MSID）** | 各机型独立熔断锁定 | 独立配置 | 各机型独立熔断锁定 |
| **启动介质选择（OTP）** | OTP 锁定默认从 eMMC 启动（`bootsel_ctrl=1`） | eMMC | 由板级引脚决定（`bootsel_ctrl=0`） |
| **硬件 TEE（`soc_tz_enable`）** | `0`（硬件未强制开启 TEE） | — | `0`（硬件未强制开启 TEE） |
| **BootROM 串口自举 / UART** | 均未禁用（保留 HiTool 串口救砖通道） | 保留串口通道 | 均未禁用（保留 HiTool 串口救砖通道） |
| **`bootargs` 校验策略** | **带签名头强制校验**（前 8 KiB 为签名区，修改任意字节均无法启动） | 明文 CRC32 环境，可调整分区表 | 明文 CRC32 环境（64 KiB），可调整分区表 |
| **原厂分区几何约束** | 须保留 160 MiB 处原厂签名 `kernel.img`，项目容器固定位于 220 MiB `trustedcore`（10 MiB） | 紧凑布局，`rootfs` 从 28 MiB 起步，内核槽位 16 MiB | 紧凑布局，`rootfs` 从 18 MiB 起步，内核槽位 11 MiB |

- **设计约束**：由于 OTP `SCS` 及相关锁位物理不可逆，一级引导必须始终使用各机型对应的原厂签名镜像；1001 / 1006 与 1002 / 1004 在 `rootfs` 起始偏移上的差异，本质上源于原厂一级引导是否强制验签 `bootargs` 及 `kernel`。
- **后续扩展方向**：1001 / 1006 的硬件 `soc_tz_enable` 为 `0`，且 220 MiB 处的 `trustedcore` 槽位已可直接承载项目镜像。若未来需要突破 1001 / 1006 无法修改 `bootargs` 或单容器 10 MiB 容量的限制，可在不改动原厂一级引导与签名 `bootargs` 的前提下，于既有启动槽位内引入二级链式引导（Stage-2 U-Boot），再从 `ext4` 分区动态加载内核、设备树与自定义启动参数。

---

## 3. 子系统适配与硬件特性

| 子系统 | 内核驱动 | 用户态接口 | 核心实现说明 |
| --- | --- | --- | --- |
| **CPU DVFS / AVS / 温控** | `cpufreq-dt`、`hi3798cv200-avs`、`hisi_thermal` | `/sys/devices/system/cpu/cpufreq/policy0`、`thermal_zone0` | 400/600/800/1200/1600 MHz 五档 OPP（默认 `performance`），800–1600 MHz 启用软件 HPM 闭环调压；80/95°C 降频、120°C 保护 |
| **3D GPU** | `panfrost`（`hisilicon,hi3798cv200-mali`） | `/dev/dri/renderD128` | 200–675 MHz 六档 OPP，读取 `SYSCTRL_SVB` 自动分档调压（FF/TT/SS），低频安全软复位 |
| **显示与 HDMI 2.0** | `histb-vdp`、`histb-hdmi` | `/dev/dri/cardN`、`/dev/cec0` | `G0` 图形层 + `V0/V1` 视频叠加层（NV12/P010、ZME 缩放、BT.601/709/2020）；HDMI 最高 4K60、SCDC、CEC、HDCP 1.4/2.2 |
| **HiVXE 2.0 媒体** | `histb-vdec`、`histb-vpss`、`histb-venc`、`histb-jpgd/jpge` | `/dev/videoN`、`/dev/mediaN` | 标准 V4L2 Request / M2M 硬解、H.264 硬编、JPEG 硬编解与四场硬件 DEI，配套 FFmpeg 9.1 |
| **DVB-C 与硬件解扰** | `mxl214` / `hi3130`+`r858`、`histb-dmx` | `/dev/dvb/adapterN/{frontend0,demux0,dvr0,ca*}` | 32 槽 CSA2 明文 CW 及配合 TF-A ADVCA SiP（`0xc200a001`）的硬件 KeyLadder（`HISTB_CA_SET_PID`/`SET_DESCR_ENC`/`SET_SK`、`ca_exclusive`、`descrambled_record_mode`），兼容 `oscam-histb` |
| **音频（模拟/HDMI/光纤）** | `hi3798cv200-aiao`、`tianlai`、`snd-soc-spdif-tx` | `/dev/snd/*` | 模拟立体声、HDMI I2S 与 S/PDIF 光纤（32–192 kHz、`S16_LE`/`S32_LE` 及 AC-3/DTS 源码直通；三路互斥使用） |
| **智能卡 / 红外 / 串口** | `hi3798cv200-sci`、`ir-hix5hd2`、`amba-pl011` | `/dev/ttySCI0`、`/dev/lirc0`、`/dev/ttyAMA0` | ISO 7816 T=0/T=1；红外内置 `rc-gehua`；UART0 固定 115200 8N1 控制台 |
| **存储与网络** | `dw_mmc-hi3798cv200`、`hix5hd2_gmac`、`realtek` PHY | `/dev/mmcblk0`、`eth0` | eMMC DDR52 / HS400；千兆以太网，通用 `hardware-identity.service` 自动继承原厂 MAC |

### 遥控器电源键与休眠策略
- **默认行为**：内核直接接管 CV200 红外电源键——1001/1002/1004 MxL214/1006 短按进入深睡（`deep`）、长按 5 秒有序关机；1004 R858 短按忽略、长按 5 秒软关机。
- **动态调整**：通过 `/sys/bus/platform/devices/standby-controller/power_key_policy` 写入 `owner short_action long_action hold_ms`（设为 `userspace` 可交由 `systemd-logind` 接管；R858 上通用 `power-key-policy.service` 自动按 DT `hisilicon,suspend-disabled` 写入 logind 禁用休眠 drop-in）。

---

## 4. 分机型关键注意事项

### DVB-IP1001
- 保留 160 MiB 处的原厂签名 `kernel.img` 勿动，项目内核固定写入 220 MiB 处的 `trustedcore`（`mmcblk0p4`）。
- eMMC 工作在 8-bit DDR52（52 MHz），无 TF 卡槽。

### DVB-IP1002
- `kernel.p4.img`（16 MiB）含 `0x20000` 前缀与 `ANDROID!` 头（`page_size = 0x4000`），写入 `mmcblk0p4`。
- TF-A BL31 编译启用 `DVBIP_PRE_SMP_APLL_1200=1`，在拉起次级核前将 Fastboot 遗留的 1596 MHz APLL 平滑切换至 1200 MHz，确保四核启动稳定。

### DVB-IP1004
- **MxL214 变体（常见 2+8 GB）**：四路 MxL214 + 板载 MT7662T；DTB 启用 `hisilicon,hold-reset-on-reboot` 保障 `8GME4R` 暖重启稳定。
- **Hi3130v200 + R858 变体（常见 2+4 GB / `004G60`）**：双路前端（R858 挂独立 `i2c3`，Receiver 0/1 分别为 `0x0a`/5.0 MHz IF 与 `0x1a`/5.5 MHz IF）+ 板载 RTL8192EU；**主板在进入低功耗下电时会直接切断 DDR4 供电，硬件不支持真 STR**，因此 DTB 固定声明 `hisilicon,suspend-disabled`，保留 C51 软关机与红外冷启开机。

### DVB-IP1006
- 同 1001 需保留 160 MiB 处原厂签名 `kernel.img`，项目内核写入 220 MiB 处 `trustedcore`（`mmcblk0p4`）。
- 网口 PHY 采用 `rgmii` + `realtek,rgmii-use-strap-delays` 保留硬件 strap 延时；MxL214C I2C1 使用 `force-polling`。

---

## 5. 分区布局、固件清单与排障

### eMMC 物理布局与镜像格式

| 机型 | HiTool 物理布局（偏移+容量 MiB） | Linux 分区与身份源 | `rootfs.img` Sparse 策略 |
| --- | --- | --- | --- |
| **1001 / 1006** | `fastboot 0+4`、`bootargs 4+4`、`deviceinfo 8+152`、`signed kernel 160+40`、`misc 200+20`、`trustedcore 220+10`、`rootfs 230+-` | `p3` deviceinfo（MAC/SN `+12 MiB`）、`p4` **内核**、`p5` **rootfs** | `android-standard`（RAW + FILL） |
| **1002** | `fastboot 0+4`、`bootargs 4+4`、`hwconfig 8+4`、`kernel 12+16`、`rootfs 28+-` | `p3` hwconfig（MAC `+160`/SN `+168`）、`p4` **内核**、`p5` **rootfs** | `raw-only-full-overwrite`（纯 RAW） |
| **1004** | `fastboot 0+1`、`bootargs 1+1`、`recovery 2+11`、`misc 13+1`、`hwconfig 14+4`、`rootfs 18+-` | `p3` **内核**、`p5` hwconfig（MAC `+160`/SN `+168`）、`p6` **rootfs** | `raw-only-full-overwrite`（纯 RAW） |

- **通用 Debian 13 服务**：首次启动由 `x-systemd.growfs` 自动扩容、`firstboot-setup.service` 完成后自清理；每次开机由 `hardware-identity.service` 按设备树自动读取身份分区并配置网卡 MAC、`ssh-hostkeys-init.service` 按需生成主机密钥。

### 运行时固件清单（`/lib/firmware/`）

| 类别 | 固件路径 | 说明 |
| --- | --- | --- |
| **DVB-C（MxL214 系列）** | `mxl214/mxl214.fw` | 1001/1002/1004 MxL214/1006 必需（Hi3130+R858 微码已内嵌驱动） |
| **HiVXE 硬件解码** | `hisilicon/histb-h264-cabac.bin`<br>`hisilicon/histb-hevc-cabac.bin`<br>`hisilicon/histb-avsp.bin` | `histb-vdec` 必需（可由内核树 `make hisilicon-firmware` 生成） |
| **无线网卡与监管域** | `rtlwifi/rtl8192eu_nic.bin`、`regulatory.db`、`regulatory.db.p7s` | 板载/外置 Realtek Wi-Fi 必需 |

### TTL 串口（`UART0` 115200 8N1）常见排障

| 现象 | 排查重点 |
| --- | --- |
| Fastboot 报 `NovelCheck` / `Authenticate` / `check kernel fail` | 核对 1001/1006 原厂签名 `kernel.img` 未被覆盖、未跨型号混刷 `bootargs` 或容器偏移 |
| `[A32] requesting AArch64 warm reset` 后无 `NOTICE:  BL31:` | 核对容器为完整同次构建的 TF-A Bundle，检查 `RVBAR`/`AARCH_MODE` 与 `0x11000000` |
| 进入系统后仅 1 核在线或 `smp-firmware` 告警 | 核对 DTB 与 TF-A BL31 同次构建（`smp-firmware@11000000` 须为 256 KiB 且 `enable-method = "psci"`） |
| 启动后等待 `root=` 超时 | 检查 HiTool 是否误开启“自动更新 bootargs 分区表”导致 `blkdevparts` 被改写 |
