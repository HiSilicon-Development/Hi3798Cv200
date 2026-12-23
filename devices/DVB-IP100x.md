# 歌华 DVB-IP100x（Hi3798CV200）机型硬件与刷机文档

本文档整理歌华 **DVB-IP1001 / 1002 / 1004 / 1006** 的主板硬件参数、机型差异、启动链、内存与分区布局，以及日常升级和串口排障参考。

返回芯片总览：[Hi3798CV200 README](../README.md) · 编解码说明：[HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0)

---

## 1. 机型硬件参数总表

四款机型的共同底座：**Hi3798CV200（高安版）+ 2 GB 内存 + 千兆网口（GMAC1）+ USB 2.0 / 3.0 + HDMI 2.0 + 模拟音频 / S/PDIF 光纤 + 智能卡槽（`SCI0`）+ 红外接收 + TTL 串口（`UART0`）**。

具体板级差异如下：

| 对比项 | DVB-IP1001 | DVB-IP1002 | DVB-IP1004（MxL214） | DVB-IP1004（R858） | DVB-IP1006 |
| --- | --- | --- | --- | --- | --- |
| **eMMC 容量与模式** | 8 GB（DDR52） | 8 GB（HS400） | 8 GB（HS400） | 4 GB（HS400） | 8 GB（HS400） |
| **TF 卡槽** | 无 | 有（`sd0`） | 有（`sd0`） | 有（`sd0`） | 无 |
| **板载 DVB-C 调谐器** | 四路 MxL214 | 四路 MxL214C | 四路 MxL214 | 双路 Hi3130v200 + R858 | 四路 MxL214C |
| **千兆网口 PHY** | RTL8211E（`rgmii-id`） | RTL8211F（`rgmii-id`） | RTL8211E（`rgmii-id`） | RTL8211E（`rgmii-id`） | RTL8211E（`rgmii` + strap 延时） |
| **板载无线网卡** | 无（支持外接 USB） | RTL8192EU（`0bda:818b`） | MT7662T（`0e8d:76a0`） | RTL8192EU（`0bda:818b`） | 无（支持外接 USB） |
| **智能卡槽（`SCI0`）极性** | 低有效 VCC / 低有效检测 | 低有效 VCC / 高有效检测 | 低有效 VCC / 低有效检测 | 开漏 VCC | 高有效 VCC / 高有效检测 |
| **设备树（DTB）** | `hi3798cv200-dvbip-1001.dtb` | `hi3798cv200-dvbip-1002.dtb` | `hi3798cv200-dvbip-1004-mxl214.dtb` | `hi3798cv200-dvbip-1004-r858.dtb` | `hi3798cv200-dvbip-1006.dtb` |
| **内核启动容器** | `trustedcore.img`（10 MiB） | `kernel.p4.img`（16 MiB） | `recovery.img`（11 MiB） | `recovery.img`（11 MiB） | `trustedcore.img`（10 MiB） |

### 各机型主板细节备忘

<a id="dvb-ip1001"></a>
#### DVB-IP1001
- 四路 MxL214 挂在 `i2c1`（地址 `0x50`，`GPIO7_4` 复位），TS 总线为 `serial-nosync` 并共用 `TSI2_CLK`。
- **原厂分区限制**：必须保留 160 MiB 处的原厂签名 `kernel.img` 不动，本项目 64 位内核固定写在 220 MiB 处的 `trustedcore`（`mmcblk0p4`）。

<a id="dvb-ip1002"></a>
#### DVB-IP1002
- 四路 MxL214C 挂在 `i2c1`（地址 `0x50`，`GPIO7_4` 复位），启用硬件 PID 过滤；网口为 RTL8211F。
- `kernel.p4.img`（16 MiB）带有 `0x20000` 前缀和 `ANDROID!` 头，写入 `mmcblk0p4`。
- 原厂 Fastboot 离开时 CPU 频率较高（1596 MHz），TF-A BL31 在拉起其余三个核心前会先把频率平滑切回 1200 MHz，保证冷启动稳定。

<a id="dvb-ip1004"></a>
#### DVB-IP1004（MxL214 / R858 两版）
- **MxL214 版（常见 2+8 GB）**：四路 MxL214 挂 `i2c2`（`GPIO8_3` 复位），板载 MT7662T 无线；设备树启用 `hisilicon,hold-reset-on-reboot` 保障 eMMC 暖重启稳定。
- **Hi3130v200 + R858 版（常见 2+4 GB）**：两颗 Hi3130v200 分别挂 `i2c2`/`i2c1`，两颗 R858 挂独立 `i2c3`（`0x0a` / `0x1a`），板载 RTL8192EU 无线。**该主板进入待机时会直接切断 DDR4 供电，硬件无法保留内存**，因此设备树禁用深睡，只保留遥控器长按 5 秒软关机与红外冷开机。
- 两版声卡均由 `GPIO9_0` 控制静音。

<a id="dvb-ip1006"></a>
#### DVB-IP1006
- 四路 MxL214C 挂 `i2c1`（`GPIO9_7` 复位，I2C 使用 `force-polling`），AIAO 音频通道 `tx-channel=3`。
- 与 1001 相同，需保留 160 MiB 处的原厂签名 `kernel.img`，项目内核固定写在 220 MiB 处的 `trustedcore`（`mmcblk0p4`）。

---

## 2. 启动流程与高安边界

### 64 位启动链路

所有机型保留原厂高安 32 位 Fastboot，由打包好的容器完成 32 位到 64 位的无感切换：

```text
原厂 32 位 Fastboot
  └─ 解压内置 Bundle 到 0x12000000
       └─ 搬运 Linux Image (0x02000000)、DTB (0x10000000)、TF-A BL31 (0x11000000)
            └─ 触发 AArch64 热复位进入 TF-A BL31 (EL3)
                 ├─ 开放非安全红外寄存器与 GICv2 Group 1
                 ├─ 提供 PSCI 1.1 多核管理、CVPM 待机与 ADVCA SiP 服务
                 └─ 跳转 Non-Secure EL2 启动 64 位 Linux 6.18.y
```

### 高安（SCS / OTP）不可逆限制

芯片出厂已熔断安全启动熔丝（`SCS`），**一级引导（Fastboot）不可跨机型混刷**，也无法刷入未签名 Fastboot：

| 项目 | DVB-IP1001 / 1006 | DVB-IP1002 | DVB-IP1004 |
| --- | --- | --- | --- |
| **高安状态** | `SCS` 启用并锁定 | 高安一级引导 | `SCS` 与解密加载均启用并锁定 |
| **`bootargs` 校验** | **前 8 KiB 强制验签**，不可修改 | 明文 CRC32，可调分区表 | 明文 CRC32，可调分区表 |
| **串口救砖（HiTool）** | 保留未禁用 | 保留未禁用 | 保留未禁用 |
| **内核槽位与 `rootfs` 起点** | `trustedcore` 10 MiB；`rootfs` 从 230 MiB 起 | `kernel` 16 MiB；`rootfs` 从 28 MiB 起 | `recovery` 11 MiB；`rootfs` 从 18 MiB 起 |

---

## 3. 内存与 eMMC 分区布局

### 保留内存规划（总内存 2 GiB）

| 区域名称 | 物理地址 | 大小与属性 | 用途 |
| --- | --- | --- | --- |
| `smp-firmware@11000000` | `0x11000000..0x1103ffff` | 256 KiB（独占） | TF-A BL31 运行区 |
| `decoder-capture@12000000` | `0x12000000..0x1bffffff` | 160 MiB（可复用 CMA） | 解码与后处理输出帧缓冲 |
| `vdec-pool@20000000` | `0x20000000..0x2effffff` | 240 MiB（独占） | VDH 硬件解码参考帧与内部工作池 |
| `linux,cma` | `0x30000000..0x3fffffff` 内 | 192 MiB（可复用 CMA） | VDP 显示与通用连续内存 |
| `venc-pool@3c000000` | `0x3c000000..0x3fffffff` | 64 MiB（独占） | H.264 硬件编码工作池 |

> 外设总线访问低 1 GiB，GPU（Mali-T720）带 40-bit MMU，可直接访问全部 2 GiB 内存。

### eMMC 分区表与刷机格式

| 机型 | HiTool 分区布局（起始 + 大小，单位 MiB） | 身份分区（原厂 MAC/SN） | 内核 / 根分区 | `rootfs.img` 格式 |
| --- | --- | --- | --- | --- |
| **1001 / 1006** | `fastboot 0+4` · `bootargs 4+4` · `deviceinfo 8+152` · `原厂 kernel 160+40` · `misc 200+20` · `trustedcore 220+10` · `rootfs 230+-` | `mmcblk0p3`（`deviceinfo`） | `p4` 内核 / `p5` 根分区 | Android Sparse（RAW + FILL） |
| **1002** | `fastboot 0+4` · `bootargs 4+4` · `hwconfig 8+4` · `kernel 12+16` · `rootfs 28+-` | `mmcblk0p3`（`hwconfig`） | `p4` 内核 / `p5` 根分区 | Android Sparse（纯 RAW） |
| **1004** | `fastboot 0+1` · `bootargs 1+1` · `recovery 2+11` · `misc 13+1` · `hwconfig 14+4` · `rootfs 18+-` | `mmcblk0p5`（`hwconfig`） | `p3` 内核 / `p6` 根分区 | Android Sparse（纯 RAW） |

---

## 4. 使用说明与系统特性

### 首次刷机与在线升级
- **首次线刷**：从 [firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest) 下载对应机型线刷包。用 HiTool 烧录时，**务必关闭“自动更新 bootargs 中分区表信息”**，且保持 `deviceinfo` / `hwconfig` 不勾选以保留本机 MAC 和序列号。
- **日常升级**：开机后接入 [repo](https://github.com/HiSilicon-Development/repo) 官方 APT 源，执行 `sudo apt update && sudo apt upgrade` 即可无损升级内核、头文件与配套软件。
- **首次开机自动完成**：自动扩容根分区占满 eMMC、自动继承原厂有线 MAC、自动生成本机独立 SSH 密钥。

### 遥控器电源键与休眠
- 默认由内核接管：1001 / 1002 / 1004 MxL214 / 1006 **短按深睡，长按 5 秒关机**；1004 R858 **短按忽略，长按 5 秒软关机**。
- 可通过 `/sys/bus/platform/devices/standby-controller/power_key_policy` 动态修改策略（格式：`owner short_action long_action hold_ms`）。

### 运行时固件清单（`/usr/lib/firmware/`）
- **DVB-C 调谐器**：`mxl214/mxl214.fw`（MxL214/MxL214C 机型必需；Hi3130+R858 微码已内置驱动）。
- **视频硬解**：Linux 6.18.y 已将 H.264/HEVC/AVS+ 所需硬件表直接内置在内核中，**不再需要外部 `/usr/lib/firmware/hisilicon/` 文件**。
- **无线网卡**：板载 RTL8192EU 需要 `rtlwifi/rtl8192eu_nic.bin`，MT7662T 需要 `mt7662.bin` 与 `mt7662_rom_patch.bin`。

---

## 5. 串口（TTL）常见问题排查

调试串口固定为 **`UART0`（115200 8N1）**，常见启动报错与排查方向：

| 串口现象 | 常见原因与排查 |
| --- | --- |
| Fastboot 报 `NovelCheck` / `Authenticate` / `check kernel fail` | 1001/1006 的原厂 `kernel.img`（160 MiB 处）被覆盖，或跨型号混刷了 `bootargs` / 内核槽位 |
| 打印 `requesting AArch64 warm reset` 后无 `NOTICE: BL31:` | 内核容器损坏或未打包完整 TF-A BL31，请重新烧录官方内核镜像 |
| 进系统后只有 1 颗核心在线 | DTB 与 TF-A BL31 版本不匹配（检查 `smp-firmware@11000000` 是否为 256 KiB） |
| 等待 `root=` 超时卡住 | HiTool 误勾选了“自动更新 bootargs 分区表”，请取消勾选后重新烧录 `bootargs.img` |
