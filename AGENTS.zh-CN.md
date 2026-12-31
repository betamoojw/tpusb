# AGENTS.md（简体中文版）

[English](AGENTS.md) | 简体中文

本指南面向在此仓库中工作的 AI 代理。详细说明位于各子文档中；修改某个领域的内容前，请先阅读对应文档。

## 项目

`tpusb` 是用于 OpenKNX UP1 上 RP2040 的固件（也支持 PiPico-BCU-Connector，仅引脚不同）。它将设备变成 KNX USB 接口（HID ↔ KNX TP），为使用此类接口的程序提供真实硬件，以便进行测试。切换模式后（按住按钮 4 至 10 秒再松开，或通过属性 251），设备会改为呈现为带有 KNXnet/IP 服务器的 USB 网卡（参见 [Network.md](docs/agents/Network.md)）；此功能不得改变 HID 模式的行为。

限制：
- 不包含 KNX 协议栈，也不包含应用程序；总线通信仅使用 [tpuart](https://github.com/OpenKNX/tpuart) 库。
- 仅支持 cEMI，不支持 EMI1/EMI2。
- 数据路径中不得使用堆内存或 STL，任何时候都不得阻塞；缓冲区已满时，遵循 [UsbCemi.md](docs/agents/UsbCemi.md) 的规定。
- 仅构建所需内容。
- TinyUSB（包括 `Serial`）只能在 `src/TPUsb/UsbPort.cpp` 中使用，且必须持有 `UsbLock`，否则设备会挂起（参见 [Architecture.md](docs/agents/Architecture.md)）。
- 网络：不使用 lwIP，不在中断中执行 IP 代码；设备通过 AutoIP（RFC 3927）选择自身地址，不提供 DHCP 服务器，因此计算机**绝不会**从设备获得网关或 DNS；不支持路由、安全功能或 TCP。

## 子文档

这些文档刻意不使用 `@` 引入，以便仅在需要时载入上下文。

| 文件 | 内容 |
|---|---|
| [docs/agents/Architecture.md](docs/agents/Architecture.md) | 数据流、执行上下文、USB 锁、看门狗、缓冲区、源文件 |
| [docs/agents/UsbCemi.md](docs/agents/UsbCemi.md) | HID、设备功能、cEMI 代码、属性 |
| [docs/agents/Tp.md](docs/agents/Tp.md) | 发送、确认、总线监视器、时间戳 |
| [docs/agents/Network.md](docs/agents/Network.md) | 网络模式：NCM、微型网络、KNXnet/IP、模式切换、假设 |
| [docs/agents/Address.md](docs/agents/Address.md) | 物理地址：USB、总线、闪存存储 |
| [docs/agents/Build.md](docs/agents/Build.md) | 构建、环境、名称和标识符、配置开关、刷写、引导加载程序、引脚、按钮、LED、版本和依赖、许可证 |
| [docs/agents/Testing.md](docs/agents/Testing.md) | 测试、PC 程序、trace、对比 |
| [docs/agents/Decisions.md](docs/agents/Decisions.md) | 设计决策、ASSUMPTIONS、只能在硬件上验证的事项 |

[README.md](README.md) 仅面向设备用户；所有开发相关内容应放在本指南和 `docs/agents/` 中。

## 安全

- **未经用户要求，绝不得向真实总线发送报文。** 除非用户明确要求，否则不得刷写固件，也不得打开已连接的设备进行访问。验证应使用测试和 PC 程序（参见 [Testing.md](docs/agents/Testing.md)）。
- `TpLink::handOver()` 是唯一调用 `pushTransmitQueue()` 的位置，必须保持这一约束。
- 每种固件都能发送报文；不存在仅监听版本。
- **借用的 USB 标识符**（其他厂商的标识符，例如 16D0:0491）只能放在 `platformio.local.ini` 中（不得纳入 Git），以此构建的固件绝不得对外分发。默认的 7660:1000/1001 仅限内部使用（无法通过公开信息确认该 VID 的所有者），不得用于产品；相关说明位于 `src/main.cpp` 顶部。
- 固件绝不会自行向总线发送任何报文；KNXnet/IP、AutoIP 和模式切换也不会触发此类发送。

## 语言

仓库中的所有内容均使用英语：文档、注释、固件、脚本和工具的全部输出（包括 USB 文本和测试消息），以及提交信息。标识符使用英语，成员变量以 `_` 开头。

关于总线行为的未经证实的陈述，必须在代码和 [Decisions.md](docs/agents/Decisions.md) 中标记为 **ASSUMPTION**。

## 常用命令

```
pio run -e develop_UP1                                       # firmware with trace
pio test -e native                                           # tests on the chip emulator
pio run -e host                                              # the device as a PC program
```

以上命令依次用于构建带 trace 的固件、在芯片模拟器上运行测试，以及将设备固件构建为 PC 程序。

## 证据

关于协议的陈述必须引用 KNX 规范或数据手册中的文档名称、章节和页码；仅提供引用，不复制其中的原文。无法提供文档依据的内容，必须在代码和 [Decisions.md](docs/agents/Decisions.md) 中标记为 **ASSUMPTION**。

## 代码风格

- **每个成员变量都必须带有 `_` 前缀**，无一例外。
- 注释、文档和标识符使用英语。
- 命名空间遵循 tpuart 的方式：`src/TPUsb/` 下的所有内容均位于 `TPUsb` 命名空间中；每个子文件夹对应一个同名命名空间（如 `TPUsb::Hid`、`TPUsb::Network`）；包含头文件时始终使用完整路径（如 `"TPUsb/Hid/HidFrame.h"`）。只有 `src/main.cpp` 位于该目录之外。宏保留 `TPUSB_` 前缀。
- 数据路径中不得使用堆内存或 STL（参见“项目”）；测试代码（`test/`、`tools/host/`）可以使用。

## 项目工作方式

- 每次修改版本或依赖时，必须同步维护 `library.json`、`CHANGELOG.md` 和 `platformio.ini` 中的 tpuart 版本；详情参见 [Build.md](docs/agents/Build.md) 的“Version and dependencies”章节。如果它们不一致，`scripts/pc_build.py` 会阻止 PC 构建。
- `CHANGELOG.md` 从用户角度编写，并遵循 tpuart 的格式（`* New:`、`* Change:`、`* Fix:`、`* Note:`）。
- 许可证：tpusb 源代码采用 EUPL-1.2（[LICENSE](LICENSE)）；编译后的固件包含 tpuart（GPLv3），并按 GPLv3 分发（参见 [Build.md](docs/agents/Build.md) 的“Licence”章节）。不得修改 `LICENSE` 的文本，也不得更改外部代码的许可证标注。
- 修改某个领域的内容前，先阅读对应子文档；改变行为后，必须在同一次修改中更新对应子文档。
- 使用 `pio test -e native` 和 `develop_UP1` 固件构建进行验证；除非用户要求，否则不得刷写固件或打开任何 USB 设备进行访问。
