# Testing.md - 测试

[English](Testing.md) | 简体中文

属于 `AGENTS.md`。

用途：说明如何在无硬件情况下进行验证，以及如何在设备上记录和比较两个程序的行为。

PC 构建使用的替代头文件（`Arduino.h`、TinyUSB 配置）位于 `test/test_tpusb/native/`（与 tpuart 一致）；测试和 PC 程序都会使用这些文件。

## 测试

`pio test -e native` 在 tpuart 的芯片模拟器上运行除 `main.cpp` 和 `UsbPort` 外的全部固件代码（NCN5130 在进程内模拟一条总线，时钟由测试手动控制）。测试环境位于 `test/test_tpusb/Rig.h`。

| 文件 | 内容 |
|---|---|
| `test_protocol.cpp` | HID 规则、设备功能、属性、规范测试用例、Trace |
| `test_link.cpp` | 发送、接收、确认、总线故障、总线监视器、输出缓冲区满 |
| `test_bootloader.cpp` | 启动引导加载程序的命令；验证它不会由总线触发 |
| `test_management.cpp` | 所有地址分配方式、存储（文件格式、旧扇区继承） |
| `test_network.cpp` | 微型网络：ARP、ICMP echo、UDP、多播、分片、队列满、AutoIP（探测、宣告、冲突、防御、速率限制）、不响应 DHCP |
| `test_knxip.cpp` | KNXnet/IP：搜索（含扩展搜索）、描述、连接和错误代码、隧道（计数器、重复、超时）、总线监视器、设备管理、引导加载程序命令 |
| `test_ncm.cpp` | 使用 TinyUSB 的真实 NCM 类接收 USB 网卡数据（在 PC 上编译）：包含多个数据报的 NTB、超大帧、环形缓冲区满、空 NTB |
| `test_mode.cpp` | 按钮序列（4-10 秒窗口）、通过 HID 写入属性 251、USB 模式存储 |

## PC 程序

`pio run -e host` 会将设备构建为一个 PC 程序：HID 报告以文本行的形式读写（执行 `--help` 可查看所有选项）。不提供选项时使用自身模拟总线；使用 `--virtual <ip>:<port>` 时，通过 TCP 连接 tpuart 的 TP 总线模拟器（`Emulator::Bus::Tcp`）。该程序不会打开 USB 或真实总线。

使用 `--knxip <port>` 时，KNXnet/IP 服务会改为运行在 **127.0.0.1** 的 UDP Socket 上（仅回环：绑定到该地址，只向 127.x 地址发送；不会使用组播或局域网地址）。`BUS`、`VOLT`、`ACK`、`PROG` 行仍然有效；`MODE 0|1` 会报告切换到另一模式后的重启。

## Trace

启用 trace 的环境会在串口中输出每个 HID 报告，并附带自启动以来的微秒时间：

```
1234567 H>D [64] 01 13 09 00 08 00 01 0F 01 00 00 03
1234601 D>H [64] 01 13 0A 00 08 00 02 0F 02 00 00 03 01
1250000 # bus connected
```

`H>D` 表示数据来自计算机，`D>H` 表示数据发往计算机；末尾零会被省略，方括号中的数字是报文长度。`#` 表示事件，`# lost n` 表示检测到数据缺口，`# restarted by watchdog` 表示设备此前曾挂起。未打开控制台时，设备最多保存最后 160 条记录。

## 比较两个程序

1. 刷入启用 trace 的固件环境，打开控制台并开始记录。
2. 在第一个程序中执行一次操作（例如在 ETS 中建立连接），保存 Trace。
3. 在第二个程序中执行相同操作，并保存为另一个文件。
4.逐行比较两个 Trace：消息顺序、消息内容，以及时间戳中的间隔。

Trace 包含本地安装中的通信数据，因此 `*.log` 已排除在 Git 之外。
