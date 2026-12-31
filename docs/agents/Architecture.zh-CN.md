# Architecture.md - 结构与数据流

[English](Architecture.md) | 简体中文

属于 `AGENTS.md`。

用途：修改代码前了解整体结构，包括各部分的调用关系、执行上下文以及使用的缓冲区。

```
计算机 ─ USB ─ UsbPort ─ main.cpp ─ UsbServer ─ CemiServer ─ TpLink ─ tpuart ─ TPUART ─ 总线
                                          │            │
                                      HidFrame     Management ─ Device ─ AddressStore ─ flash
                                      （Trace 在各处监听）
```

在网络模式下，`IpServer` 替代 `UsbServer`（其下仍使用相同的 `CemiServer`、`TpLink` 和 `Device`）：

```
计算机 ─ USB-NCM ─ UsbPort ─ ring ─ main.cpp ─ NetStack ─ KnxIpServer ─ CemiServer ─ TpLink ─ tpuart ─ TPUART ─ 总线
                                                    │（ARP、ICMP echo、UDP）          │
                                                    └ AutoIp                       Management ─ Device ─ AddressStore ─ LittleFS
```

除 `main.cpp` 和 `UsbPort` 外，其他部分均可脱离硬件运行。`UsbServer` 或 `IpServer` 是完整的设备实现：测试和 PC 程序可以像 `main.cpp` 一样向其传入和读出报告或数据报。网络模式详情参见 [Network.zh-CN.md](Network.zh-CN.md)。两个模式共用相同的内存（由 `main.cpp` 分配），运行时只占用实际使用模式的内存。

## 从计算机到总线

1. TinyUSB 接收到报告，`UsbPort` 将其放入环形缓冲区（64 个）。
2. `UsbServer::receiveReport()` 组装报告，并区分设备功能与 cEMI。
3. `CemiServer` 自行回答本地管理请求，将 L_Data.req 转换为 TP 报文，并将报文排入 `TpLink`（最多 12 条）。
4. `TpLink` 每次只向库传递一条报文，因此每次确认都能明确对应到其原始请求。

## 从总线到计算机

1. 库在定时器中断中读取数据，并在那里决定是否确认。
2. `loop()` 中收到完整报文后，将其交给 `TpLink`，再交给 `CemiServer`。
3. 发往自身地址和广播地址的报文首先由 `Management` 处理；已在此处回答的报文不会再发送给计算机。
4. `UsbServer`拆分报文并放入输出环形缓冲区（96 个报告）。

## 执行上下文

只有 TinyUSB（包括填充输入环形缓冲区；网络模式下还包括 `tud_network_recv_cb` 中的纯复制帧环形缓冲区）以及库的定时器中断和确认决策会在中断中运行。其他内容均在主循环中运行；主循环中不进行等待。**中断中不存在 lwIP，也没有 IP 代码：**`NetStack` 和 `KnxIpServer` 在主循环中运行，`TpLink` 也只从主循环调用。如果帧环形缓冲区已满，`tud_network_recv_cb` 会拒绝继续接收（返回 `false`）；主循环持有 `UsbLock` 后通过 `tud_network_recv_renew()` 恢复接收。

## 禁止在未持有锁时调用 TinyUSB

**规则：**TinyUSB（包括 `Serial` 和简单查询）只能在 `src/TPUsb/UsbPort.cpp` 中调用，并且调用时始终持有 `UsbLock`。

TinyUSB 在中断中处理事件。只有持有 `__usb_mutex` 时才能重新进入自身。如果主循环在未持有该锁时调用 TinyUSB，可能会在 TinyUSB 持有内部端点锁（`tu_edpt_claim()`，所有端点共用一个锁）时中断调用方；之后如果调用方需要同一个锁，就会在同一个核心上永久等待，导致设备停止。串口接口尤其容易触发此问题，因为只有串口会从中断中申请端点。此前曾在启用 trace 的总线监视器运行约 49 秒后出现。

- `UsbLock` 先释放锁，再立即让 TinyUSB 运行一次，以处理中断期间到达但仍挂起的数据。
- 持有锁期间不得执行耗时操作或等待。`Serial.write()` 在缓冲区满时会等待，`if (Serial)` 会调用 `yield()`；因此 `UsbPort::print()` 只写入能够确保立即容纳的数据。
- **核心库本身也违反了此规则：**每次 `loop()` 后都会调用 `yield()`，它会在没有锁的情况下发送串口数据。`UsbPort.cpp` 会替代此行为。
- 输入环形缓冲区始终保持一个写入者和一个读取者：`onSetReport()` 可能在中断或主循环中运行，但始终持有 `__usb_mutex`，因此不会同时运行两次。

`scripts/check_usb_lock.py` 会检查所有构建：一旦 TinyUSB 调用出现在 `UsbPort.cpp` 之外，或者核心库的 `yield()` 进入程序，构建就会失败。

## 看门狗

第二道保障：如果主循环停止超过 2 秒，设备会重启。最长允许暂停通常是擦除闪存扇区（通常约 45 ms，最多约 400 ms）。看门狗只在 `setup()` 完成后启用。在进入引导加载程序前，固件会在跳转前一刻关闭看门狗（引导加载程序不会喂看门狗）。通过控制台 1200 波特方式进入引导加载程序时，跳转同样在主循环中执行：TinyUSB 回调（`--wrap=_Z21TinyUSB_Port_EnterDFUv`）只设置标志；`enterBootloader()` 保存设置、分离 USB，并继续喂看门狗约 100 ms，然后跳转。原因是在中断或持有 `__usb_mutex` 时关闭看门狗并跳转，会导致网络模式下设备挂起：锁一直保持，主循环在锁中等待，而看门狗没有被喂养。该问题于 2026-12-16 观测到，仅在接收停止时出现；修复接收问题后，旧跳转方式在硬件上不再挂起。具体原因仍属 **ASSUMPTION**，新方式作为安全保障保留。

首次格式化 LittleFS 在启用看门狗前的 `setup()` 中完成；后续写入会在各步骤之间喂看门狗（参见 `src/TPUsb/FlashSettings.cpp`）。切换 USB 模式时的重启会预先关闭看门狗。

Trace 会在启动时报告一次看门狗原因（`restarted by watchdog`），首次打开控制台时再次报告。如果出现该消息，始终表示需要调查的错误。计算机会看到设备断开并重新连接，此时运行模式为 00h。

## 缓冲区满时的行为

| 缓冲区 | 行为 |
|---|---|
| 输入（64 个报告） | 新报告丢失，并写入 Trace |
| 发送队列（12 条） | 立即对 L_Data.req 返回否定确认 |
| 网络输入环（8 帧） | 暂停接收，直到主循环腾出空间；超大帧按丢失处理 |
| 网络输出（8 帧） | `NetStack` 丢弃，并由 `dropped()` 统计 |
| 每个连接的 12 条 cEMI 消息 | 其中 3 条仅用于回复和确认；否则丢弃新消息 |
| 输出（96 个报告） | 每条消息要么完整放入，要么完全不放入；其中 16 个槽位预留给回复和确认 |
| 输出且无人读取 | 1 秒后丢弃所有等待消息，见下文 |
| Trace（160 条） | 删除最旧条目，并在下一行报告丢失数量 |

**计算机程序关闭，但设备仍处于总线监视器：**运行模式保持不变，直到有人修改、发送 M_Reset 或拔出设备。设备继续监听，并每秒丢弃一次累积的数据（Trace 中重复输出 `host not reading`）。一个报告可能已在 USB 缓冲区中且无法撤回：下一个程序会首先读取过期报告，之后由 lost 位表示数据缺口。

## 源文件

命名空间和目录与 tpuart 一致：公共部分位于 `TPUsb`，仅属于某一种 USB 模式的部分位于 `TPUsb::Hid` 和 `TPUsb::Network`。

| 文件 | 职责 |
|---|---|
| `src/main.cpp` | 顶部定义名称和标识符（`src/TPUsb/DeviceIdentity.h` 中也声明部分常量）；硬件相关的按钮、LED、看门狗、主循环及 USB 模式选择 |
| `src/TPUsb/UsbPort` | 唯一访问 TinyUSB 的入口：HID、NCM 网卡和控制台 |
| `src/TPUsb/Network/IpServer`、`src/TPUsb/Network/KnxIpServer` | 网络模式：脱离硬件的完整设备实现、KNXnet/IP（搜索、连接、隧道、设备管理） |
| `src/TPUsb/Network/NetRing` | 网卡输入环形缓冲区及回调规则（不依赖硬件） |
| `src/TPUsb/Network/NetStack`、`src/TPUsb/Network/AutoIp`、`src/TPUsb/Network/Net.h` | 微型网络：以太网、ARP、ICMP echo、UDP、自身地址 |
| `src/TPUsb/ButtonGesture.h` | 按钮序列（编程模式、切换模式、引导加载程序） |
| `src/TPUsb/Hid/UsbServer` | 设备功能及向计算机输出；脱离硬件的完整设备实现 |
| `src/TPUsb/Hid/HidFrame` |拆分和组装 HID 报告 |
| `src/TPUsb/CemiServer`、`src/TPUsb/Cemi` | cEMI 消息及 cEMI ↔ TP 转换 |
| `src/TPUsb/TpLink` | 与 tpuart 的连接，也是唯一发送报文的位置 |
| `src/TPUsb/Management` | 地址分配 |
| `src/TPUsb/Device`、`src/TPUsb/AddressStore`、`src/TPUsb/FlashSettings` | 状态、属性、存储（PA、USB 模式、LittleFS） |
| `src/TPUsb/Trace` | Trace |
| `src/TPUsb/Config.h` | 其他所有配置开关 |
