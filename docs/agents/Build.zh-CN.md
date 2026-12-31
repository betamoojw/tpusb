# Build.md - 构建与刷写

[English](Build.md) | 简体中文

属于 `AGENTS.md`。

用途：说明构建环境、名称和标识符、配置开关、引脚、引导加载程序、设备操作、版本和许可证。

## 构建

需要 [PlatformIO](https://platformio.org)。使用以下命令构建固件：

```
pio run -e release_UP1
# 结果：.pio/build/release_UP1/firmware.uf2
```

| 环境 | 设备 | Trace |
|---|---|---|
| `develop_UP1`（默认） | OpenKNX UP1 | 是 |
| `release_UP1` | OpenKNX UP1 | 否 |
| `develop_PIPICO_BCU_CONNECTOR` | OpenKNX PiPico-BCU-Connector | 是 |
| `release_PIPICO_BCU_CONNECTOR` | OpenKNX PiPico-BCU-Connector | 否 |
| `host`、`native` | PC 程序和测试（参见 [Testing.zh-CN.md](Testing.zh-CN.md)） | |

**每种固件都能向总线发送报文。**环境名称遵循其他 OpenKNX 仓库：`develop_` 表示带 trace，`release_` 表示正式固件，后接 OGM-HardwareConfig 中的设备名称。开发板之间仅引脚不同（参见“引脚”）。所有继承 `[rp2040]` 的环境都会运行 `scripts/check_usb_lock.py`。

当前仅支持 RP2040。Raspberry Pi Pico 2（RP2350）和无线变体尚未配置；未验证其 `Interface::RP2040`、时钟和 `UsbLock`。

启用 trace 时，设备额外提供串口；未启用时，设备只呈现为纯 HID 或纯网络卡。

每种固件都支持两种模式：HID 接口或带 KNXnet/IP 的 USB 网卡（参见 [Network.zh-CN.md](Network.zh-CN.md)）。具体模式保存在闪存中，可在运行时切换。

设备使用总线前，**物理地址必须符合线路要求且未被占用**（参见 [Address.zh-CN.md](Address.zh-CN.md)）。

## 设置名称和标识符

设备向外报告的名称和标识符位于 `src/main.cpp` 顶部，可直接修改，也可通过构建参数设置：

| 参数 | 默认值 | 用途 |
|---|---|---|
| `TPUSB_VID`、`TPUSB_PID` | `0x7660`、`0x1000` | HID 模式的 USB 标识符 |
| `TPUSB_NET_PID` | `0x1001` | 网络模式的 USB PID；需要独立于 HID，以避免 Windows 使用 HID 驱动 |
| `TPUSB_USB_MANUFACTURER` | "OpenKNX" | USB 厂商名称，最多 32 字符 |
| `TPUSB_USB_PRODUCT` | "OpenKNX USB Interface" | HID 产品名称，最多 32 字符 |
| `TPUSB_NET_USB_PRODUCT` | "OpenKNX USB Network" | 网络模式 USB 产品名称 |
| `TPUSB_NET_ADAPTER` | "USB Interface" | Windows 网卡名称；由“USB 厂商名 + 空格 + 此文本”组成，默认为“OpenKNX USB Interface”，最多 32 字符 |
| `TPUSB_NET_NAME` | "OpenKNX USB Interface" | ETS IP 搜索中显示的名称，最多 30 字符 |
| `TPUSB_MANUFACTURER` | `0x00FA` | KNX 厂商代码 |

可在 `platformio.local.ini` 中为自定义环境设置：

```ini
[env:develop_UP1_own_name]
extends = rp2040
build_flags =
  ${rp2040.build_flags}
  -D TPUSB_VID=0x16D0
  -D TPUSB_PID=0x0491
  -D TPUSB_USB_PRODUCT='"My Interface"'
```

**7660:1000（HID）和 7660:1001（网络）仅供内部使用。**无法公开确认 VID 7660 的所有者，因此不适合产品。借用的标识符（例如 16D0:0491）仅用于自己的测试，绝不能分发设备或固件。正式分发设备需要使用自己的标识符。

### ETS 中的名称

ETS 根据 VID/PID 列表识别 KNX USB 接口，并使用列表中的名称，而不是 USB 产品文本。ETS 还会读取本地 `C:\ProgramData\KNX\Falcon\knx_interfaces.xml` 文件中的条目。该文件包含版本号；ETS 更新可能覆盖或删除条目。

ETS 不认识 7660:1000，可采用以下方式：

1. **每台计算机注册一次：**

   ```
   powershell -ExecutionPolicy Bypass -File tools\add-interface-to-ets.ps1
   ```

   可附加 `-VendorId`、`-ProductId`、`-Manufacturer`、`-Name`、`-File`、`-Remove` 或 `-Force` 参数，然后重启 ETS。脚本会在 `<Interfaces>` 中写入接口条目；手动修改也可以。

2. **使用已存在于 ETS 列表中的标识符：**例如 7660:0002 或其他厂商标识符。此方式仅供测试，绝不能用于分发。

网络模式无需注册：ETS 会通过 `TPUSB_NET_NAME` 在 IP 搜索中发现设备。

## 配置开关（`src/TPUsb/Config.h`）

| 参数 | 默认值 | 用途 |
|---|---|---|
| `TPUSB_TRACE` | 0 | 启用 Trace |
| `TPUSB_ACK_GROUPS` | 0 | 设为 1 时确认所有组地址报文 |
| `TPUSB_MASK` | `0x0310` | cEMI mask（参见 [UsbCemi.zh-CN.md](UsbCemi.zh-CN.md)） |
| `TPUSB_PIN_TX`、`TPUSB_PIN_RX`、`TPUSB_PIN_LED`、`TPUSB_PIN_BUTTON` | 0、1、6、7 | 引脚（在 `src/main.cpp` 中设置） |

自定义环境应放在 `platformio.local.ini` 中（不纳入 Git，该文件可能不存在）。**借用的 USB 标识符只能放在该文件中，并且只能用于测试；不得分发用此标识符构建的固件。**

## GitHub Action

`.github/workflows/build.yml` 会在每次推送、拉取请求或手动执行时运行测试、为每种设备构建 Release 固件并生成发行 ZIP。构建产物包含两个 `.uf2` 和一个 ZIP。

ZIP 由 `scripts/build_release.py` 生成，结构与其他 OpenKNX 设备一致：`Firmware/<设备>/` 中包含 `.uf2` 和上传脚本，相关脚本位于 `data/`，还包含 `Readme-Release.txt` 和 `add-interface-to-ets.ps1`。上传使用 `tools/upload-firmware.ps1`，因为通用的 OGM-Common 脚本只查找 Pico 的 USB 厂商 ID（2E8A），无法找到 tpusb。

**通过标签发布：**标签必须与 `library.json` 中的版本一致（不带 `v`，例如 `0.1.0`）。测试和构建通过后，工作流会创建 GitHub Release 和 ZIP。如果 `CHANGELOG.md` 中存在对应版本章节，其内容会作为发行说明；只要章节标记为 `unreleased`，工作流就会停止。没有对应章节时，版本会作为预发布版本。

## 版本和依赖

修改版本或依赖时，必须同步维护：

- `library.json`：固件版本及依赖的 tpuart 标签。
- `CHANGELOG.md`：每个版本一个章节，格式采用 `* New:`、`* Change:`、`* Fix:`、`* Note:`。
- `platformio.ini`：`[rp2040]` 和 `[pc]` 中的 `lib_deps` 使用相同的 tpuart 标签。

当前测试版本为 0.2.0；首个正式版本预计为 1.0.0。固件本身不嵌入版本号。

`scripts/pc_build.py` 会检查 `library.json` 和 `platformio.ini` 的 tpuart 标签是否一致，以及库版本是否与 `CHANGELOG.md` 首个章节一致。只要首个章节仍为 `unreleased`，`library.json` 可使用较低的测试版本。

## 许可证

tpusb 源代码采用 **EUPL-1.2**（许可证文本位于 `LICENSE`）。固件静态链接采用 GPLv3 的 tpuart 库。EUPL-1.2 将 GPL v2/v3 列为兼容许可证，因此完成后的固件按 **GPLv3** 分发，并需同时提供 tpusb 和 tpuart 的源代码。

引入的其他库（arduino-pico 核心和 Adafruit TinyUSB）采用 MIT 或类似宽松许可证。

## 引脚

引脚以 OGM-HardwareConfig 中的定义为准。环境通过 `-D TPUSB_PIN_*` 设置引脚；未设置时使用 UP1 值。

| 开发板（环境） | UART0 TX、RX | LED（HIGH = 点亮） | 按钮（接地） | TPUART SAVE（未使用） |
|---|---|---|---|---|
| OpenKNX UP1（`*_UP1*`） | 0、1 | 6 | 7 | 5 |
| PiPico-BCU-Connector（`*_PIPICO_BCU_CONNECTOR*`） | 0、1 | 21 | 22 | 20 |

UP1 详情：

| 功能 | 引脚 | 说明 |
|---|---|---|
| UART TX、RX | 0、1 | |
| TPUART SAVE | 5 | tpusb 不使用 |
| LED | 6 | HIGH 时点亮 |
| 按钮 | 7 | LOW 时按下，使用内部上拉 |

固件只将 TX 和 LED 配置为输出，不会修改其他引脚。

UP1-TAS-4x 在 `UP1.h` 中使用自己的 LED 和按钮映射；不要使用本段默认值直接刷写，而应设置对应的 `TPUSB_PIN_LED` 和 `TPUSB_PIN_BUTTON`。

## 刷写与引导加载程序

进入引导加载程序后，设备会显示为可复制 `.uf2` 文件的驱动器：

- 通过 USB 写入厂商专用属性 250。
- 网络模式下通过 KNXnet/IP 设备管理写入属性 250。
- 启用 trace 时，可通过串口以 1200 波特打开端口触发；PlatformIO 刷写时会使用此方式。
- 按住按钮并插入 USB。
- 按住按钮 15 秒。
- BOOTSEL（仅在其他固件仍在运行时）。

### USB 命令

计算机使用 M_PropWrite，将固定密钥 `tpusbBTL`（8 字节）写入设备对象的厂商专用属性 250（定义位于 `src/TPUsb/CemiServer.h`）。设备确认后会等待 100 ms 再进入引导加载程序；尚未保存的地址会先被写入。该命令不增加额 USB 接口。

- 密钥错误：返回普通拒绝错误 `01h`（03_06_03 第 109 页），不执行任何操作。
- 总线上不存在此属性，读取和编程模式下也不可用。
- 读取属性时应返回以零填充到 8 字节的字符串 `"tpusb"`。
- 写入前应断开其他程序与接口的连接。
- 不支持此命令的旧固件只能使用按钮。
- `tools/bootloader.ps1` 可执行上述操作：支持 Windows 下的 USB，以及使用 `-Ip` 的 KNXnet/IP 设备管理；公共逻辑位于 `tools/common.ps1`。

**PiPico-BCU-Connector：**Raspberry Pi Pico 搭配 NanoBCU 或 MicroBCU；使用 USB 和 KNX 时务必使用 USB 隔离器。V00.03 电路板的编程和复位按钮因硬件缺陷无法正常工作（V00.04 起修复），该版本只能通过软件属性 251 切换模式，并使用 Pico 上的 BOOTSEL 进入引导加载程序。芯片为 NCN51xx；固件会尝试 19200 和 38400 波特。该板仅完成构建，尚未在硬件上验证。

## 按钮与 LED

| 操作 | 结果 |
|---|---|
| 短按（少于 2 秒） | 切换编程模式 |
| 2 至 4 秒 | 无操作 |
| 按住 4 至 10 秒再松开 | 切换 HID/网络模式并重启；从第 4 秒起 LED 快速闪烁 |
| 10 至 15 秒 | 无操作 |
| 按住 15 秒 | 进入引导加载程序 |
| 按住按钮插入 USB | 进入引导加载程序 |

| LED | 含义 |
|---|---|
| 常亮 | 编程模式 |
| 闪烁两次 | 未连接计算机 |
| 闪烁一次 | 未连接总线 |
| 短闪 | 收发报文 |

模式也可通过属性 251 切换（参见 [Network.zh-CN.md](Network.zh-CN.md)）。
