# Network.md - 网络模式（通过 USB 网卡使用 KNXnet/IP）

[English](Network.md) | 简体中文

属于 `AGENTS.md`。

用途：说明设备的第二种 USB 模式——通过 USB 的微型网络以及运行在该网络上的 KNXnet/IP 服务，包括结构、服务、错误代码、假设和硬件验证事项。

参考文档：03_08_02 Core v01.06.02（以下简称“Core”）、03_08_03 Device Management v01.05.01（IP 分配：v01.07.03）、03_08_04 Tunnelling v01.07.01、03_06_03 EMI_IMI v01.04.02、03_05_01 Resources v01.10.01、03_08_01 Overview（表 1）。

## 两种模式、一个固件

设备运行在以下 USB 模式之一；模式保存在闪存中（默认 HID；旧状态仍可读取，详见下文）。

| | HID | 网络 |
|---|---|---|
| USB | HID 接口（启用 trace 时附带控制台） | CDC-NCM 网卡（启用 trace 时附带控制台） |
| 标识符 | `TPUSB_VID` / `TPUSB_PID`，默认 7660:1000 | `TPUSB_VID` / `TPUSB_NET_PID`，默认 7660:1001 |
| 用途 | 原有 HID 接口，行为不变 | ETS 可通过 IP 搜索发现的 KNXnet/IP 接口 |
| 服务端 | `UsbServer` | `IpServer`（加 `NetStack`） |

总线部分（`CemiServer`、`TpLink`、`Management`、`Device`）保持相同。

### 切换模式

- **按钮：**按住 4 至 10 秒后松开。从第 4 秒起，LED 每 100 ms 快闪一次，松开即切换。超过 10 秒后停止闪烁；此时松开不会切换模式。按住 15 秒进入引导加载程序。按住少于 2 秒切换编程模式；2 至 4 秒无操作。设备保存新模式并重启。
- **属性：**设备对象中的厂商专用属性 `PID_TPUSB_MODE = 251`，可通过 USB 或 KNXnet/IP 设备管理访问；绝不能通过总线访问。读取时返回 `t p u s b M D` 和当前模式（0 为 HID，1 为网络）。写入时使用相同密钥加模式值；密钥或模式错误时返回 01h；写入相同模式时确认成功但不执行任何操作。设备在确认收集完成后重启，最长等待 3 秒。`tools/mode.ps1` 可读取和切换模式（Windows 下支持 USB 或 `-Ip`）。
- **存储：**使用小型 LittleFS，详见下文。

## USB：CDC-NCM 与 Adafruit TinyUSB

**可行性：**可在同一个固件中实现。Adafruit TinyUSB（核心库 5.6.0 中的 3.7.4 版本）包含 NCM 类（`class/net/ncm_device.c`、`TUD_CDC_NCM_DESCRIPTOR`），通过 `-D CFG_TUD_NCM=1` 启用（参见 `platformio.ini`）。核心库的 `lwIP_USB_NCM` 不适用于此项目：

| 实现方式 | 结论 |
|---|---|
| **Adafruit TinyUSB、`UsbPort.cpp` 中的自定义 `NcmInterface`、自定义微型网络层**（已采用） | HID 和控制台保持不变；不引入第二套 USB 栈 |
| 核心库的 `lwIP_USB_NCM` | 依赖核心库的 `USB.h`、其互斥锁，并在低优先级中断中运行 lwIP；无法与 Adafruit TinyUSB 共存 |
| 两个固件 | 不需要 |

实现影响：

- `tud_network_recv_cb()` 在 USB 中断或持有 `__usb_mutex` 时运行，只将数据复制到环形缓冲区（8 帧，每帧 600 字节；一个写入者、一个读取者）。环形缓冲区满时返回 `false`；主循环持有 `UsbLock` 后通过 `tud_network_recv_renew()` 恢复接收。
- `tud_network_xmit_cb()` 同步复制数据。发送（`tud_network_can_xmit()`、`tud_network_xmit()`）只允许主循环持有 `UsbLock` 时执行。
- 中断中**不运行**任何 IP 代码，也不使用 lwIP；所有 IP 工作（`NetStack`、`KnxIpServer`）都在主循环中执行，`TpLink` 同样如此。
- 网络模式下，设备作为复合设备呈现（设备类别 Misc/Common/IAD；参见 `UsbPort::begin`）：包含 NCM 控制和数据接口；启用 trace 时附带控制台，此时不提供 HID。
- 使用独立 PID，使 Windows 不会复用 HID 模式记住的驱动。
- 固件自行响应 `GET_NTB_PARAMETERS`；否则 Windows 不会启动网卡（参见“Windows：代码 10”）。

## 微型网络（`NetStack`、`AutoIp`）

设备和计算机都不使用固定地址，而是从 `169.254.0.0/16`（掩码 `255.255.0.0`）中自行选择地址。

| 网络层 | 行为 |
|---|---|
| Ethernet | 接受自身 MAC、广播、`01:00:5E:00:17:0C`（224.0.23.12）；从每个帧学习计算机 MAC |
| ARP | 查找并保护自身地址（见下文），回答自身地址的请求 |
| IPv4 | 接受自身地址、广播地址和 224.0.23.12；丢弃分片，不检查头部校验和 |
| ICMP | 仅对自身地址响应 echo（ping） |
| UDP | 监听端口 3671（KNXnet/IP）；其他端口静默丢弃 |

不提供路由或其他服务（无 DNS、TCP、mDNS）。除 AutoIP 的 ARP 包外，设备不会自行向网络或总线发送报文；网络流量均为响应。

**AutoIP（`AutoIp`，RFC 3927）：**设备从 `169.254.1.0` 至 `169.254.254.255` 中选择地址。地址由以太网地址派生，因此通常每台设备的地址不同，同一设备通常始终使用相同地址。

- **搜索：**计算机每次连接设备时等待最多 1 秒，然后发送三次 ARP probe（间隔 1 至 2 秒），再等待 2 秒，最后确认地址并发送两次宣告（RFC 3927 §2.2.1、§2.4）。整个过程通常为 4 至 7 秒。只有计算机收集到探测后，才会继续进行下一步。
- **搜索期间冲突：**如果另一个主机使用或探测该地址，设备选择下一个地址；从第十次冲突起，每分钟最多选择一次（RFC 3927 §2.2.1）。
- **搜索后冲突：**先发送一次宣告进行防御；如果对方在 10 秒内仍坚持使用，设备放弃地址并重新搜索（RFC 3927 §2.5 b）。地址冲突时，`IpServer::setAddress` 会结束现有 KNXnet/IP 连接。
- ARP 响应发送给所有主机，而不仅是发起请求的主机（RFC 3927 §2.5）。
- **没有地址时**，设备不回答、不接收任何数据。
- **计算机自行选择地址：**设备不是 DHCP 服务端，请求不会得到响应。计算机不会从设备获得网关或 DNS，互联网连接保持不变。计算机网卡也可能具有其他地址，只要知道设备地址，设备仍会响应。
- KNXnet/IP 中报告分配方式为 8（AutoIP），能力位为 2（03_08_03 §2.5.5 至 §2.5.7，第 10-11 页）。
- Trace 使用 `AutoIP 169.254.x.y` 和 `AutoIP address gone`。

03_08_01 Overview 表 1 要求 KNXnet/IP 设备支持 ARP、ICMP 和 UDP。**未实现 IGMP**（**ASSUMPTION**：在只有一台计算机的点对点链路上无影响；计算机仍会将组播发送到 MAC `01:00:5E:00:17:0C`）。

## KNXnet/IP 服务端（`KnxIpServer`，端口 3671）

该服务端像 `UsbServer` 一样脱离硬件运行：`IpServer` 管理 `TpLink`、`CemiServer` 和 `KnxIpServer`；数据报来自 `NetStack`（或 PC 程序中的 Socket），并通过 `UdpOutput` 发回。

### 支持的服务（Core 第 23-31 页；Tunnelling 第 31-34 页；Device Management 第 24-25 页）

支持：

- SEARCH_REQUEST
- SEARCH_REQUEST_EXTENDED
- DESCRIPTION_REQUEST
- CONNECT_REQUEST
- CONNECTIONSTATE_REQUEST
- DISCONNECT_REQUEST
- TUNNELLING_REQUEST / ACK
- DEVICE_CONFIGURATION_REQUEST / ACK

不支持路由、KNX IP Secure、TCP、远程诊断和远程配置。

- **协议族版本均为 1：**Core、Device Management、Tunnelling 各使用版本 1。Core 版本 2 要求 TCP；2026-10-29 曾观察到 ETS6 尝试使用 TCP；设备不需要 TCP。
- **搜索：**响应包含控制端点、设备信息（TP1 媒体、来自标识符的名称、序列号、PA、MAC、路由组播 `0.0.0.0`）和协议族。扩展搜索会额外返回扩展设备信息，并且每个请求的 DIB 最多一次；SRP 支持编程模式（01h）、MAC（02h）、服务（03h）和 DIB（04h）。未知强制条件会导致不响应（Core 第 34-36 页）。名称最多 30 字符；启用发送锁时附加 `" (listen)"`。
- **描述：**包含设备信息、协议族、IP 配置（03h）、当前 IP 配置（04h）、已知地址（05h）、隧道信息（07h）和扩展设备信息（08h）。隧道槽位、最大 APDU 和占用状态由客户端读取。Core 表 4 并未要求在此处提供隧道信息，但真实设备会提供；此处按此实现（**ASSUMPTION**，尚未与 ETS6 比对）。
- **HPAI：**`0.0.0.0:0` 表示使用数据报的源地址回复；其他值表示回复到指定地址。
- **连接：**只允许一个隧道连接，使用设备物理地址（Tunnelling 第 9 页），以及一个设备管理连接。额外连接返回 `E_NO_MORE_CONNECTIONS (24h)`。连续 120 秒没有 CONNECTIONSTATE_REQUEST 或其他通信时，连接通过 DISCONNECT_REQUEST 自动结束（Core 第 13-14 页）。
- **计数器与确认：**计数器起始值为 0；计数器正确时处理请求并返回 ACK；重复计数器只返回 ACK；其他情况忽略（Tunnelling 第 32-33 页）。未知 channel 返回带 `21h` 的 ACK。
- 设备发送数据时，等待 1 秒接收 ACK（管理通道等待 10 秒），并重复一次（管理通道最多重复三次）；超时未收到 ACK 时结束连接。
- **队列：**每个连接最多缓存 12 条 cEMI 消息，其中 3 条仅用于回复和确认；队列满时丢弃新消息。
- **版本：**头部版本不是 `10h` 时返回 `E_VERSION_NOT_SUPPORTED (02h)`（Core 第 20 页）。

### 连接错误代码

| 情况 | 代码 |
|---|---|
| 未知连接类型（例如远程日志、对象服务器） | `22h E_CONNECTION_TYPE` |
| tunnel layer 为 raw 或未知 | `23h E_CONNECTION_OPTION` |
| 第二个隧道或第二个管理连接 | `24h E_NO_MORE_CONNECTIONS` |
| 未知 channel | `21h E_CONNECTION_ID` |
| 版本错误 | `02h` |

在 raw 模式中，规范可能要求返回 `29h E_TUNNELLING_LAYER`，而一致性测试 TSSH 30106-30108 使用 `23h`；两者冲突，因此此处采用 **ASSUMPTION：23h**。

### 隧道与 cEMI（Tunnelling 第 31-34 页；03_06_03）

- **Link layer：**L_Data.req 转发到 TP，总线上的 L_Data.con 和 L_Data.ind 原路返回。源地址始终为设备自身地址（与 HID 一致；规范要求替换原来的 0000，此处始终强制替换）。
- **总线监视器（TUNNEL_BUSMONITOR，层 80h）：**切换到总线监视器并发送 L_Busmon.ind；此时不再发送数据链路层报文。断开连接后恢复普通运行模式。
- 隧道只接受 L_Data.req（以及 M_Reset.req）；其他消息只确认，不执行。
- 设备管理请求后执行 `syncMode()`，重新同步运行模式：仅在打开总线监视器隧道时启用总线监视器。
- **设备管理：**支持设备对象（类型 0）、cEMI Server 对象（类型 8）和 KNXnet/IP 参数对象（类型 11，03_05_01 §4.9 第 144 页）上的 M_PropRead、M_PropWrite 和 M_Reset：
  - PID 1：对象类型
  - PID 51：工程安装标识符
  - PID 52：PA（可写）
  - PID 53：无更多地址
  - PID 54 至 69：IP 配置、MAC、组播、TTL 16、能力、状态
  - PID 76：名称
  - PID 79：保留配置
  - cEMI Server 上的 `PID_MAX_INTERFACE_APDU_LENGTH (68)` 固定为 254（03_05_01 §4.7.16，第 123 页）
- 回复只发往管理连接，绝不会进入隧道；L_Data.* 消息也不会发往管理连接。

## 存储：LittleFS

PA 和 USB 模式保存在 `/tpusb.cfg` 中（8 字节：`tps1`、PA、模式、校验字节），位于小型 LittleFS 中（`board_build.filesystem_size = 0.0625m`，64 KB，位于旧扇区下方）。写入时先创建 `/tpusb.new`，再重命名；中途失败不会破坏旧文件。只有设置发生变化且总线静止时才写入（先等 2 秒，最晚不超过 10 秒）。挂载和首次格式化在启用看门狗前的 `setup()` 中完成；写入时，在各步骤之间喂看门狗。

- 无法挂载（例如存在其他固件残留）：格式化文件系统；外部固件文件保持不变。
- 自身配置文件无法读取：使用默认值，并在 Trace 中记录 `stored settings unreadable`；下次修改会替换该文件。
- **地址继承：**如果不存在新配置文件，但旧扇区（最后一个扇区，记录 `tpu1`）中保存了地址，则只继承一次 PA，并写入新配置文件（Trace：`address taken over from the old sector`）；旧扇区不会擦除。
- 测试接口 `SettingsFile` 不需要真实闪存。

## ETS

- **HID 模式：**ETS 需要在 `C:\ProgramData\KNX\Falcon\knx_interfaces.xml` 中注册 USB 标识符（参见 [Build.zh-CN.md](Build.zh-CN.md) 的“ETS 中的名称”）。
- **网络模式：**ETS通过组播 `224.0.23.12` 和单播搜索发现接口，名称来自 `TPUSB_NET_NAME`；**无需**额外注册。ETS 中必须选择设备对应的网卡作为网络适配器。
- **Windows：**网卡首先尝试 DHCP，然后自行从 `169.254.0.0/16` 中选择地址；不会获得**网关或 DNS**。Windows可能将该网卡标记为“无 Internet”，但仍保留其他网卡到互联网的路由。

## Windows：代码 10（NTB divisor）

**症状：**Windows 将网卡（接口 MI_02、服务 UsbNcm）显示为代码 10，状态为 `0xC0000483 (STATUS_DEVICE_HARDWARE_ERROR)`；描述符、控制台和总线运行正常。

**原因：**Windows 更新 KB5124008 后，`UsbNcm.sys` 会检查 `GET_NTB_PARAMETERS` 的响应：要求 `wNdpOutDivisor` 不小于 4 且为 2 的幂（不得超过 `dwNtbOutMaxSize`），要求 `wNdpOutAlignment` 不小于 4，并要求余数小于 divisor。核心库中的 TinyUSB（`class/net/ncm_device.c`、`ntb_parameters`）将 divisor 报告为 1。hathach/tinyusb PR 3914 已在上游修复为 4（已在 RP2040 与 Windows 11 下确认）。

**修复：**`src/TPUsb/UsbPort.cpp` 对 `GET_NTB_PARAMETERS` 自行返回一张表：两个 divisor 均为 4；其他值与库保持一致（大小来自 `CFG_TUD_NCM_*`，alignment 为 4，余数为 0）。实现通过 linker wrap `--wrap=netd_control_xfer_cb`（参见 `platformio.ini`）；其他请求继续交给库处理，无需修改已安装的库。`scripts/check_usb_lock.py` 会检查成品程序中，驱动表指向替代函数而不是库函数；若核心库更新后 wrap 意外失效，构建会失败。若新版核心库已包含 PR 3914，应移除 wrap、替代表和相应检查。

divisor 为 4 与发送格式一致：NTB 中每个数据报都从 4 的倍数位置开始（头部 12 字节、NDP 8 字节、每个条目 4 字节，之后是数据大小加 `XMIT_ALIGN_OFFSET`）。

**库的其他已知问题（不修复，仅记录）：**

- **PR 4304：**无数据报的 NTB 会阻塞接收。`recv_validate_datagram()` 允许空 NTB 通过，但 `recv_transfer_datagram_to_glue_logic()` 不释放缓冲区，可能导致接收停止。正常情况下 Windows 不发送空 NTB。
- **Link message / PR 3761：**原文不可用；根据代码分析，消息不会丢失，项目不调用 `tud_network_link_state()`，因此链路始终视为开启。
- `notification_xmit_state` 在 alt 0 → alt 1 后不会重置：首次交换（speed、connected）后状态保持 DONE，再次切换卡关闭或开启时不会发送新通知。重启设备或重新插拔可能恢复该状态；此行为需硬件验证。

## NTB 包含多个数据报时接收停止

**症状：**Windows 曾通过 DHCP 获得地址（当时设备仍提供 DHCP 服务），之后无法收到 ARP、ping 和搜索回复；主循环和总线仍继续运行。

**原因：**NCM 类的 `recv_transfer_datagram_to_glue_logic()` 每次调用 `tud_network_recv_renew()` 只传递一个数据报。如果 NTB 包含多个数据报，其余数据报会一直等待下一次调用。在只有一个接收缓冲区（`CFG_TUD_NCM_OUT_NTB_N = 1`）时不会启动新的传输，因此接收停止。

**修复：**`NetRing::receive()`（位于 `src/TPUsb/Network/NetRing.cpp`，由回调 `tud_network_recv_cb` 调用）在每个已接受帧或已吞噬的超大帧后调用 `tud_network_recv_renew()`。TinyUSB 会处理嵌套调用（tinyusb issue 2711），一次性将 NTB 中的数据放入环形缓冲区。环形缓冲区满时，回调不会继续嵌套调用，而是返回 `false`；一旦 `UsbPort::netFront()` 持有 `UsbLock` 并发现有空间（`resumeNeeded()`），就恢复读取同一 NTB 中的剩余数据报。回调在中断或持有 `__usb_mutex` 时运行，嵌套调用只设置标志；其他调用者（`netd_xfer_cb`、`netFront()`）在自己的上下文中正常调用。

启用 `TPUSB_TRACE` 时最多每秒记录一次 `network input full` 或 `network frames too big, dropped`。

**测试：**`test_ncm.cpp` 在 PC 上编译已安装库的真实 `class/net/ncm_device.c`（通过 `scripts/pc_build.py` 使用测试文件中的模拟 usbd），并按 `UsbPort.cpp` 方式连接回调。测试覆盖一个、三个、六个数据报的 NTB、NTB 中间的超大帧、环形缓冲区在 NTB 中间变满，以及缓冲区恢复后继续读取。旧回调（不调用 renew）会使四个测试失败。

## 网卡名称与引导加载程序挂起

- **名称：**Windows 根据 iManufacturer、空格和 NCM 接口字符串组成网卡名称（实测为“OpenKNX tpusb network”）。接口字符串来自 `TPUSB_NET_ADAPTER`（默认 `"USB Interface"`，因此完整名称为“OpenKNX USB Interface”），并通过 `DeviceIdentity::_network._adapterText` 写入描述符。ETS IP 搜索名称独立于网卡名称，由 `TPUSB_NET_NAME` 控制。
- **网络模式下 1200 波特挂起：**通过 1200 波特打开控制台后未进入引导加载程序，随后无法打开 COM 端口，设备保持连接。问题表现符合回调死锁：`tud_cdc_line_state_cb` 从 `tud_task()`（中断或持有 `__usb_mutex`）中调用 `TinyUSB_Port_EnterDFU()`；旧固件会在那里关闭看门狗并调用 `reset_usb_boot()`。若跳转失败，锁会一直保持，主循环在 `UsbLock` 中挂起且无法重启。具体跳转失败原因未记录（**ASSUMPTION**）。该问题在 2026-12-16 接收停止时观察到；修复接收问题后，即使使用旧回调，1200 波特方式也能在设备上正常进入引导加载程序，因此挂起可能只发生在接收停止时，原因仍需确认。
- **新保障：**回调只设置标志；主循环中的 `enterBootloader()` 保存设置、分离 USB，并持续喂看门狗直到跳转前；若主循环在此之前死锁，看门狗会重启设备。
- **硬件上待验证：**主循环跳转是否能在网络模式下成功，以及 `reset_usb_boot()` 后看门狗是否仍可运行（因此关闭看门狗必须放在跳转前一刻）。

## ASSUMPTIONS

- 一台计算机上连接两台设备时，两块网卡都位于 `169.254.0.0/16`；程序必须绑定到正确网卡（ETS 会选择网卡）。
- 未实现 IGMP（参见上文）。
- raw/其他层使用错误代码 23h（与 Core 的 29h 冲突）。
- 描述中包含隧道信息和扩展设备信息（尚未与 ETS6 比对）。
- 隧道中的源地址始终为设备地址。
- 网络模式仍保留 mask 0310h（与 HID 模式一致）。
- 隧道地址等于设备 PA（方案 A）。
- Device Management 在无 ACK 时重复 3 次、等待 10 秒，参照 Device Management 第 24-25 页，与隧道模式一致。

## 只能在硬件上验证

插入设备后，Windows 选择自身地址的耗时，以及 ETS6 如何搜索 169.254 地址。

其他硬件验证项目包括：Windows 11 识别 NCM 设备（可能显示为“USB Ethernet/RNDIS Gadget”或内置 NCM 驱动）、无网关网络配置下的防火墙行为、ETS6通过该网卡进行 IP 搜索、总线监视器吞吐量（NTB 大小）、运行时切换模式（通过 `rp2040.reboot()` 重启；Trace 可能将该重启显示为看门狗重启）、USB运行时首次格式化和写入 LittleFS（闪存擦除会阻塞中断和 XIP）、旧扇区 PA继承。

在无硬件情况下已可验证：`pio test -e native`（网络、KNXnet/IP、模式切换、存储）。PC 程序中的 KNXnet/IP 服务也可运行在回环接口上（参见 [Testing.zh-CN.md](Testing.zh-CN.md)）。
