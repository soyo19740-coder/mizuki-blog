---
title: "CDCAM ESP32-P4 烧录与串口排障笔记"
published: 2026-12-10T15:08:42+08:00
description: 整理 CDCAM ESP32-P4 固件烧录、串口日志抓取、启动验证与 CDBUS Bridge 图片传输排障流程。
image: ''
tags: [CDCAM, ESP32-P4, esptool, 串口调试, CDBUS, 固件烧录]
category: 软件笔记
draft: false
pinned: false
comment: true
lang: zh-CN
---

# CDCAM ESP32-P4 烧录与串口排障笔记

整理日期：2026-12-10  
实际烧录与日志记录：2026-12-06  
适用固件包：`cdcam_固件及说明_20261205`

## 1. 本次结果与关键结论

- 实际识别到芯片为 **ESP32-P4 revision v3.2**，符合本次固件要求。
- 用户已完成烧录；启动日志确认应用加载成功、32MB PSRAM 自检通过、OV5647 摄像头识别成功。
- 写入 `capture_ctrl=1` 后，日志显示生成约 6.5KB JPEG，并完成设备端分包发送。
- 最初 CDBUS GUI 无法显示图片，最终由用户确认：**本次硬件与软件配置需要使用 CDBUS Bridge，换用后图片传输、显示成功。**
- GUI 里的寄存器配置文件存在与固件不匹配的问题，是后续需修正的独立事项；没有证据证明它是本次图片不显示的根因。

必须分清三个接口的用途：

| 链路 | 用途 | 本次相关参数 |
|---|---|---|
| 电脑 → ESP32-P4 USB-Serial/JTAG | 烧录、读取芯片信息 | 下载接口曾为 COM66；烧录参数 `-b 460800` |
| 电脑 → USB 转 TTL → 板子调试 UART | 抓取固件文本日志 | **2000000 波特率，8N1，无流控** |
| 电脑 → USB → CDBUS Bridge → RS-485/CDBUS → 摄像头板 | GUI 读写参数、接收图片 | 运行时日志显示总线双波特率为 **2000000 / 20000000** |

**串口号由 Windows 分配，会随接口、设备和连接状态变化。COM66、COM36、COM65 都是本次历史记录，不能固定照搬。**

## 2. 固件文件及烧录地址

本次固件目录：

```text
D:\LifeApps\weix_file\xwechat_files\wxid_3aqd0foci31q12_b90b\msg\file\2026-12\cdcam_固件及说明_20261205
```

| 文件 | 大小 | 用途 | 写入地址 |
|---|---:|---|---|
| `bootloader.bin` | 32272 字节 | 引导程序 | `0x2000` |
| `partition-table.bin` | 3072 字节 | 分区表 | `0x10000` |
| `cdcam.bin` | 396496 字节 | 主程序 | `0x20000` |
| `1.md` | 251 字节 | 原始 Linux 烧录命令 | 不烧录 |

原始命令中的 `/dev/ttyACM0` 是 Linux 设备名；Windows 应改成实际 COM 号。

原命令引用 `bootloader/bootloader.bin` 和 `partition_table/partition-table.bin`，但本次包里的三个 BIN 都直接位于同一目录，因此 Windows 命令中去掉了这两个子目录前缀。

**地址以本固件包为准，不使用其他 ESP32 教程的通用地址。**

## 3. Windows 烧录环境安装

### 3.1 检查 Python

在 PowerShell 执行：

```powershell
python --version
python -m pip --version
Get-Command python
```

本次环境的 `python` 指向 `C:\Espressif\tools\python\python.exe`，安装日志显示使用 Python 3.11 对应的软件包。

如果电脑存在多个 Python，安装和运行工具时应使用同一个解释器。通过 `python -m ...` 调用，可避免 `esptool.exe` 没加入 PATH 的问题。

### 3.2 安装 esptool

```powershell
python -m pip install --upgrade esptool
python -m esptool version
```

本次安装成功版本为 **esptool 5.7.0**。安装过程自动安装了 `pyserial` 等依赖，后续可以使用 `serial.tools.list_ports` 检测串口。

成功标志：

```text
Successfully installed ... esptool-5.7.0 ... pyserial-3.5 ...
```

末尾的 pip 新版本提示不代表安装失败，无需为本次烧录专门升级 pip。

若需复现本次工具版本，可安装：

```powershell
python -m pip install esptool==5.7.0
```

已有 BIN 时只需 Python 和 esptool，**不需要为了烧录重新安装、编译完整 ESP-IDF 工程**。

## 4. 检测 USB 串口、确认芯片

### 4.1 列出串口

```powershell
python -m serial.tools.list_ports -v
```

本次成功识别下载接口时的输出：

```text
COM66
    desc: USB 串行设备 (COM66)
    hwid: USB VID:PID=303A:1001 SER=80:F1:B2:D7:3F:C0 ...
```

本次出现过的设备区别：

| 端口 / 标识 | 解释 |
|---|---|
| COM8、COM9、COM18、COM19，`BTHENUM` | 蓝牙串口，不用于此次烧录 |
| COM65，`0403:6001` | FTDI USB 转串口；仅凭此标识无法判断接的是 TTL 还是其他接口 |
| COM66，`303A:1001` | 本次确认的 ESP32-P4 USB-Serial/JTAG 下载接口 |
| COM36，`2E3C:5742` | 本次识别的 CDBUS Bridge 设备串口，用于相应图片通信链路 |

不确定端口时，拔下目标设备前后各执行一次命令，比较消失和重新出现的端口。

### 4.2 进入下载模式

连接板子的 USB 下载接口，使用支持数据传输的 USB 线。若自动连接失败，且板上有 BOOT、RESET/EN 按钮：

1. 按住 BOOT。
2. 按一下 RESET/EN。
3. 松开 BOOT，再执行芯片识别。

普通 USB 转 RS-485 接口不能直接用于下面的 esptool BIN 烧录流程。

### 4.3 读取芯片信息

先关闭占用该下载串口的串口助手。以本次实际端口为例：

```powershell
python -m esptool --chip esp32p4 -p COM66 chip-id
```

本次实际返回：

```text
Connected to ESP32-P4 on COM66:
Chip type:          ESP32-P4 (revision v3.2)
Features:           Dual Core + LP Core, 400MHz
Crystal frequency:  40MHz
USB mode:           USB-Serial/JTAG
MAC:                80:f1:b2:d7:3f:c0
```

工具提示 `ESP32-P4 has no chip ID. Reading MAC address instead.` 是用 MAC 代替芯片 ID 的说明，不是连接失败。

### 4.4 检查固件兼容性

进入固件目录：

```powershell
Set-Location -LiteralPath 'D:\LifeApps\weix_file\xwechat_files\wxid_3aqd0foci31q12_b90b\msg\file\2026-12\cdcam_固件及说明_20261205'

python -m esptool image-info .\cdcam.bin
```

本次实际检查结果：

```text
Detected image type: ESP32-P4
Flash size: 4MB
Flash freq: 80m
Flash mode: DIO
Minimal chip revision: v3.1
Maximal chip revision: v3.99
Checksum: ... (valid)
Validation hash: ... (valid)
Project name: cdcam
App version: v2.0-10-gc2c3be8
Compile time: Dec 5 2026 14:52:16
ESP-IDF: v6.0.2-dirty
```

实际芯片 v3.2 在镜像声明的 v3.1～v3.99 范围内，兼容。

## 5. 本次烧录命令

### 5.1 本次实际端口版本

确认 PowerShell 当前位于固件目录后执行：

```powershell
python -m esptool --chip esp32p4 -p COM66 -b 460800 --before default-reset --after hard-reset write-flash --flash-mode dio --flash-freq 80m --flash-size 4MB 0x2000 bootloader.bin 0x10000 partition-table.bin 0x20000 cdcam.bin
```

### 5.2 更换端口后的通用版本

```powershell
Set-Location -LiteralPath 'D:\LifeApps\weix_file\xwechat_files\wxid_3aqd0foci31q12_b90b\msg\file\2026-12\cdcam_固件及说明_20261205'

python -m serial.tools.list_ports -v
$flashPort = Read-Host '请输入实际下载串口号，例如COM66'

python -m esptool --chip esp32p4 -p $flashPort chip-id

# 上一条命令成功识别芯片且版本兼容后，再执行下一条。
python -m esptool --chip esp32p4 -p $flashPort -b 460800 --before default-reset --after hard-reset write-flash --flash-mode dio --flash-freq 80m --flash-size 4MB 0x2000 bootloader.bin 0x10000 partition-table.bin 0x20000 cdcam.bin
```

参数说明：

| 参数 | 含义 |
|---|---|
| `--chip esp32p4` | 指定目标芯片 |
| `-p COM66` | 选择实际下载串口 |
| `-b 460800` | 烧录通信速率参数，不是应用日志速率 |
| `--before default-reset` | 写入前尝试自动复位并连接下载模式 |
| `--after hard-reset` | 完成后尝试硬复位 |
| `write-flash` | 写入 Flash |
| `--flash-mode dio` | 本次镜像 Flash 模式 |
| `--flash-freq 80m` | Flash 频率 80MHz |
| `--flash-size 4MB` | 本次固件包使用的 Flash 配置 |
| 三组地址和文件名 | 分别写入引导、分区表和主程序 |

完成判断：三个文件均写入并校验成功，过程无致命错误。完成后按 RESET/EN 或重新上电，查看启动日志。

若连接失败，先检查端口占用、下载模式和数据线；若传输不稳定，可将 `-b 460800` 改成 `-b 115200` 重试。本次正常流程没有要求先执行整片 `erase-flash`。

## 6. 串口日志抓取

### 6.1 调试串口参数

本次固件应用日志使用：

```text
波特率：2000000
数据位：8
校验位：无
停止位：1
流控：无
接收显示：文本 / UTF-8
```

启动日志明确显示调试 UART 使用 **GPIO38、GPIO37**。接线时按板卡原理图确认 TX/RX 对应关系，使用兼容板卡电平的 USB 转 TTL，连接板端 TX 到适配器 RX，并共地；不要把 RS-485 A/B 当成 TTL TX/RX。

**COM66 是已验证的 USB 下载接口，不等于应用日志一定从 COM66 输出。**本次固件选择 UART 控制台，不能仅通过修改 USB-Serial/JTAG 的波特率来保证读到应用日志。

### 6.2 使用串口助手抓取

1. 检测并选择实际连接调试 UART 的 USB 转 TTL 串口。
2. 设置 `2000000 / 8N1 / 无流控`，启用时间戳和保存接收日志。
3. 清空接收窗口，按一下 RESET/EN 或重新上电。
4. 保留完整启动过程，以及进入应用后至少 30 秒日志。
5. 操作 GUI 单拍时继续抓取，记录点击时间，便于对应拍照日志。

建议分别保存 `启动日志.txt` 和 `单拍拍照日志.txt`。

### 6.3 使用命令行观察

esptool 已安装的 pyserial 也提供串口终端：

```powershell
$logPort = Read-Host '请输入调试UART串口号，不一定是下载串口'
python -m serial.tools.miniterm $logPort 2000000 --raw --encoding utf-8
```

终端打开后按板子 RESET/EN，观察输出；按 `Ctrl+]` 退出。若需要带时间戳保存原始记录，优先使用串口助手的保存功能。串口助手与命令行终端不要同时占用同一端口。

### 6.4 “开头正常、后面乱码”的原因

本次开始时可读到：

```text
ESP-ROM:esp32p4-eco7-20260109
rst:0x1 (POWERON),boot:0x20b (SPI_FAST_FLASH_BOOT)
load:...
entry 0x4ffab2ca
```

随后出现乱码。原因排查重点是 **ROM 与固件阶段的 UART 输出速率可能不同**；本次改为固件的 2000000 后抓到了清晰应用日志。

在 2000000 下，最开始的 ROM 文本可能不清楚，应重点观察后续引导和应用输出。不要仅凭乱码认定烧录损坏或芯片虚焊。

## 7. 如何从日志确认启动和焊接情况

### 7.1 主程序加载成功

```text
boot: chip revision: v3.2
boot.esp32p4: SPI Speed : 80MHz
boot.esp32p4: SPI Mode : DIO
boot.esp32p4: SPI Flash Size : 4MB
boot: Loaded app from partition at offset 0x20000
main_task: Calling app_main()
```

说明 Flash 可读、程序加载和执行成功。

### 7.2 PSRAM 识别、自检通过

```text
esp_psram: Found 32MB PSRAM device
esp_psram: Speed: 200MHz
esp_psram: SPI SRAM memory test OK
```

这是本次 PSRAM 关键证据：完成了初始化和启动内存测试，不只是读到了芯片 ID。

### 7.3 摄像头控制通信成功

```text
ov5647: Detected Camera sensor PID=0x5647
sensor_init: Format in use:MIPI_2lane_24Minput_RAW10_1280x960_binning_45fps
```

说明 OV5647 被识别、控制接口可用、模式配置成功。模式名含 45fps，不等于本次实际测得 45fps。

### 7.4 图像处理任务收到帧

```text
cdcam: yuv422_buf[0] alloc: ...
cdcam: yuv422_buf[1] alloc: ...
cdcam: roi: 380,60 500x900 x8/16 -> 250x450
```

结合核对过的源码，ROI 信息在编码任务收到帧通知后输出，支持图像数据已进入处理流程；JPEG 是否完成还需看下一步的 `size` 日志或实际图片。

### 7.5 持续运行状态

```text
cd-main: bus: 1, pend t 0 r 0, irq 0, r ... (lost 0 err 0 full 0), t ... (cd 0 err 0)
cd-main: free heap: 13967336
```

本次观察期间空闲堆数值稳定，没有看到崩溃、持续内存下降或设备端通信错误。收发计数为零只表示尚未记录到收发，不能据此认定总线功能通过。

以上证据支持 CPU、Flash、PSRAM、摄像头控制及后续成像链路已工作；**功能验证不等于所有引脚焊点都经过检查，也不能代替长时间稳定性测试。**

## 8. 容易误判的启动信息

| 信息 | 本次解释 |
|---|---|
| `HOOK: no fw found (ffffffff)` | 出现在读取 `0x120000` 后；随后成功从 `0x20000` 加载应用，不能解释为主固件未烧入；该区域具体用途未在本次最终确认 |
| `load_conf: magic code = ffff`、`conf_from: 0` | 日志进入默认配置路径，不代表主程序启动失败 |
| `main_task: Returned from app_main()` | 初始化函数返回，后台任务仍在运行，不是整个应用退出 |
| 单拍后 `capture_ctrl=0` | 命令处理后会清零，不能当成写入失败 |
| 单拍后 `img_len=0` | 发送结束后会清零，事后读取零不能证明未拍到图片 |
| `write reg succeeded` | 只证明寄存器操作得到成功回复，不证明电脑收到了完整图片 |

## 9. GUI 单拍与图片排障记录

### 9.1 这版固件的拍照控制

通过 CDBUS GUI 对 `capture_ctrl`（地址 `0x005F`，1字节）写入：

| 值 | 行为 |
|---|---|
| `1` | 单拍并发送图片，首次测试使用此值 |
| `2` | 拍摄后等待主机分块读取，还需配合 `img_read` |
| `8` | 连续拍摄发送 |
| `128` / `0x80` | 取消 |

这些是寄存器操作，不能把参数名当文本命令直接发到调试 UART。

本次图片目标参数：

```text
cam_dst_addr = 00 00 00
cam_dst_port = 0x0010 （十进制16）
```

当时后台主机 net、mac 均为零，图片目标与其匹配。图片目标应随实际主机配置核对，不能只看控制命令是否成功。

### 9.2 单拍拍照成功的设备端证据

```text
I (954041) cdcam: size : 6573, skip: 0, st: 1
I (954781) cdcam: size : 6512, skip: 0, st: 1
I (955141) cdcam: size : 6555, skip: 0, st: 1
I (955331) cdcam: size : 6580, skip: 0, st: 1
```

含义：已经生成 JPEG，`size` 是图片字节数，`st: 1` 是单拍模式。

同一段日志中 `r` 从 123 增到 127，`t` 从 409 增到 520。按源码每包最多携带251字节图像数据计算，四张图需要27、26、27、27包，共107包，加4次控制回复恰好111包，与发送计数增量吻合。

结论：拍照、编码及设备端发送已工作；**设备发送成功仍不能替代电脑实际接收、重组、显示成功的验证。**

### 9.3 最终原因与解决方式

用户最终确认：**本次需要使用 CDBUS Bridge 才能完成图片传输到电脑。换用后问题解决。**

实际使用链路：

```text
摄像头板 → RS-485/CDBUS → CDBUS Bridge → USB → 电脑 CDBUS GUI
```

因此应使用与当前总线配置匹配的 Bridge。普通 USB 转 TTL 用于调试日志；不能把它与图片通信接口混用。本次结果不扩展为“所有其他适配器绝对不能传图”，只记录本次验证成功的方案。

本次排查还发现 GUI 后台曾停留在已消失的 `COM68`，状态离线；当时系统实际识别 Bridge 串口为 `COM36`。这说明更换设备后必须重新选择当前接口。该时刻的离线状态不是此前所有拍照失败现象的唯一解释。

### 9.4 独立发现：GUI 配置表与固件不匹配

当时 GUI 加载 `cdcam-v4.json`，错误定义如下：

| 地址 | 旧 GUI 定义 | 固件实际定义 |
|---|---|---|
| `0x0032` | width | `roi_x`，2字节 |
| `0x0034` | height | `roi_y`，2字节 |
| `0x0036` | skip，1字节 | `roi_w`，2字节 |
| `0x0038` | 未正确呈现 | `roi_h`，2字节 |
| `0x003A` | 未正确呈现 | `roi_scale`，1字节 |
| `0x003B` | 未正确呈现 | 真正的 `skip`，1字节 |

截图中的 `width=380`、`height=60` 实际是 ROI 的 x、y 偏移；`skip=244` 是 `roi_w=500` 的低字节，不能按截图含义直接写回。旧表的连续拍摄说明为 `0x0F`，也与本次固件的 `8` 不同。

后续应依据固件启动时打印的 `csa_list_show` 更新配置表。更新前避免“写入全部”；本次没有把该配置修正记为已完成。

## 10. 下次复现的检查顺序

1. 检查 Python、安装并确认 esptool 版本。
2. 检测实际 USB 下载串口，读取芯片型号和版本。
3. 用 `image-info` 检查本次镜像兼容性。
4. 按 `0x2000 / 0x10000 / 0x20000` 写入三份 BIN，确认写入校验成功。
5. 调试 UART 用 `2000000 / 8N1` 抓完整启动日志。
6. 确认应用加载、PSRAM 自检、OV5647 识别及后台运行。
7. 通过 CDBUS Bridge 连接 GUI，确认当前串口在线、参数读写成功。
8. 核对图片目标地址、端口与 GUI 图片接收配置。
9. 向 `capture_ctrl` 写 `1`，检查 `size : 正数 ... st: 1`。
10. 最终以电脑显示正常图片作为本次成像、传输流程的完成标准。

## 11. 资料与证据来源

- 本地固件包中的 `1.md`、分区表和 `cdcam.bin` 镜像信息。
- 本次实际 `chip-id` 输出、用户提供的启动及单拍日志、GUI 截图。
- 用户最终反馈：换用 CDBUS Bridge 后已解决图片传输问题。
- [CDCAM 项目](https://github.com/dukelec/cdcam)：之前核对过的图像采集、编码和发送逻辑。
- [CDCAM UART 默认配置](https://github.com/dukelec/cdcam/blob/master/src/sdkconfig.defaults)：调试日志波特率设置。
- [CDBUS GUI](https://github.com/dukelec/cdbus_gui)：图片接收插件与配置参考。

在线仓库会继续更新，复现时优先使用本次实际固件、镜像信息和启动日志，不用新版本网页中的默认值覆盖已确认的运行参数。
