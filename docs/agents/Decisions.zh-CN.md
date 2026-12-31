# Decisions.md - 决策与假设

[English](Decisions.md) | 简体中文

属于 `AGENTS.md`。

用途：说明设计为什么如此、哪些内容没有文档依据，以及哪些行为仍需在硬件上验证。

## 决策

| 决策 | 原因 |
|---|---|
| 仅支持 cEMI | 足以满足用途；EMI1/EMI2 都需要各自的转换实现 |
| 使用 mask 0310h | 这是唯一包含明确要求的 TP 接口配置文件（参见 [UsbCemi.zh-CN.md](UsbCemi.zh-CN.md)） |
| 不内置物理地址，出厂地址为 15.15.255 | 这是用户要求；自行猜测地址可能与线路上的设备冲突（参见 [Address.zh-CN.md](Address.zh-CN.md)） |
| 不确认组地址报文，不将地址写入芯片 | 参见 [Tp.zh-CN.md](Tp.zh-CN.md) 的“确认”章节 |
| 自行回答地址管理服务，不遵循 03_05_01 §4.7.6.3 的默认处理 | 希望设备可以像普通设备一样进行管理（参见 [Address.zh-CN.md](Address.zh-CN.md)） |
| 每次只向库提交一条报文 | 确保确认明确对应到请求，并保持发送顺序 |
| 总线故障后不发送 | 原请求已过期，计算机已放弃该请求 |
| 使用厂商专用属性启动引导加载程序，而不使用串口 | 该方式在所有固件版本中都可用，并保持纯 HID 设备形态 |
| 引导加载程序属性使用 PID 250 | 文档对空闲范围的描述不一致（155-255 或 201-255），250 同时位于两者中 |
| TinyUSB 调用必须持有锁，并替换核心库的 `yield()` | 否则主循环与中断会发生死锁（参见 [Architecture.zh-CN.md](Architecture.zh-CN.md)） |
| 看门狗超时为 2 秒 | 否则设备挂起后只能拔插；此期限为最长允许暂停时间的五倍 |
| 网络模式使用 Adafruit TinyUSB 的 NCM（`CFG_TUD_NCM`）、自定义 `NcmInterface` 和微型网络，而不使用 lwIP | 核心库的 `lwIP_USB_NCM` 依赖核心库的 USB 栈；同时使用时无法保留 HID 和控制台（参见 [Network.zh-CN.md](Network.zh-CN.md)） |
| 一个固件同时包含两种模式且可切换 | 用户要求；模式保存在闪存中，可通过按钮（按住 4 至 10 秒后松开）或属性 251 切换 |
| 中断中不执行 IP 代码，不使用 lwIP | 原因与 USB 锁相同：中断不得阻塞主循环 |
| KNXnet/IP Core、设备管理和隧道使用版本 1，不使用 TCP | Core 版本 2 要求 TCP；ETS6 曾尝试使用；设备不需要 TCP |
| 使用 AutoIP（RFC 3927）选择自身 IP，不使用固定地址、不提供 DHCP 服务 | 用户要求：支持同时连接多个设备、避免与现有网络冲突且符合规范；计算机**不会获得网关或 DNS**，仍保留通往互联网的路由。代价是计算机先尝试 DHCP，再自行选择地址；DHCP 分配 169.254 地址虽快，但 RFC 3927 §1.6 不建议这样做 |
| 不提供 DHCP 客户端或固定 IP，以反对 Core §8.5.1.1 和 §8.5.1.2 第 47 页中的相应要求 | 对端通常只有一台计算机，而且通常没有 DHCP 服务 |
| 使用 LittleFS 保存设置，而不是自定义扇区格式 | PA 和 USB 模式共用一份存储，并提供安全写入（先写新文件，再重命名）；旧扇区只读取一次 |
| raw 模式使用错误代码 23h | 规范中的 29h 和隧道描述中的 23h 相互矛盾 |
| 默认 HID 为 7660:1000，网络为 7660:1001 | 用户要求；仅供内部使用（无法公开确认 VID 所有者），不适合产品 |
| IP 搜索名称为“OpenKNX USB Interface”，与 HID 的 USB 名称相同 | 用户要求；`TPUSB_NET_NAME` 可独立修改 |
| 隧道中的源地址始终为设备地址 | 与 HID 一致；规范要求替换原来的 0000 地址 |
| 源代码采用 EUPL-1.2，固件采用 GPLv3 分发 | tpuart（GPLv3）被静态链接；EUPL-1.2 将 GPLv3 列为兼容许可证（参见 [Build.zh-CN.md](Build.zh-CN.md) 的“Licence”章节） |
| 同步维护 library.json、CHANGELOG.md 和 tpuart 版本 | 集中管理并由 `scripts/pc_build.py` 校验（参见 [Build.zh-CN.md](Build.zh-CN.md) 的“Version and dependencies”章节） |
| 仅支持 UP1 和 PiPico-BCU-Connector；环境通过构建参数设置引脚，仅支持 RP2040 | 用户要求；未提供 RP2350（Pico 2）和无线变体支持，且未验证其 `Interface::RP2040`、时钟和 `UsbLock` |
| 不提供仅监听版本（发送锁） | 用户要求：仅保留两种模式，不增加更多固件变体；所有固件都能发送 |
| 仓库中的全部内容使用英语 | 用户要求（文档、注释、输出和提交信息） |

## ASSUMPTIONS

以下内容没有规范或实际测量依据：

- 发往自身地址的 L_Data.req：肯定确认；回复以自身地址源地址的 L_Data.ind 返回；不发送到总线
- 设备自行接收广播：始终肯定确认
- 未知设备功能：不响应
- 芯片确认到达过晚：报文视为未送达
- 总线监视器时间戳假设字节之间没有间隙；无效帧设置 F 位
- 外部无法区分真实重启和仅结束连接的 `A_Restart`
- UP1 至少具有 2 MB 闪存（开发板配置为 `pico`）
- 未实现 IGMP：在只有一台计算机的点对点链路上无影响
- 描述中包含隧道信息和扩展设备信息（与实际设备一致，但未与 ETS6 比对）
- 网络模式仍保留 mask 0310h
- 网络模式通过引导加载程序属性进入引导加载程序时挂起的原因（参见 [Network.zh-CN.md](Network.zh-CN.md) 中“网卡名称与引导加载程序挂起”）

## 已澄清

- ETS6 使用本地 `knx_interfaces.xml` 文件中的条目（已于 2026-12-16 在设备上观察到）；该文件包含版本号，ETS 更新可能覆盖并删除条目（参见 [Build.zh-CN.md](Build.zh-CN.md) 的“ETS 中的名称”）。

## 只能在硬件上验证

Windows 和 ETS 中的 USB 设备识别；**在真实 USB 设备和磁盘上运行 `tools/mode.ps1`、`tools/bootloader.ps1` 和 `tools/upload-firmware.ps1`（目前只在 PC 管道、UDP 和模拟磁盘目录上验证过）**；**在 ETS 接口设置中分配 PA（README 中描述的方式，不使用 knxprod）**；启动时重建 USB 配置；真实 TPUART 的 UART 通信；运行通信时写入闪存；启用 trace 的总线监视器耐久测试；看门狗重启及 Trace 中的原因（包括刷写后是否误报）；**通过按钮切换 USB 模式（按住 4 至 10 秒再松开，尚无人硬件验证；网络模式到 HID 的软件切换已在硬件上验证）**；LED；时间戳精度。

PiPico-BCU-Connector：所有内容（引脚、LED、按钮、NCN51xx 在 19200/38400 波特下的 UART、2 MB Pico 的闪存布局、带非空旧扇区的地址继承、V00.03 电路板上的按钮）均需硬件验证；环境目前仅完成构建，引脚取自 OGM-HardwareConfig。

网络模式还需验证：Windows 11 识别 NCM 设备、无网关时的 Windows 防火墙和网络配置、ETS6通过网卡进行 IP 搜索、运行时切换模式（以及 `rp2040.reboot()` 是否在 Trace 中显示为“restarted by watchdog”）、USB 运行时首次格式化和写入 LittleFS，以及在 2 秒看门狗约束下运行、旧扇区 PA 继承（参见 [Network.zh-CN.md](Network.zh-CN.md)）。
