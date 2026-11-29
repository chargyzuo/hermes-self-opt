# Huawei CPU Defend 诊断 — Ping 丢包排查

当内网 ping 交换机管理 IP 丢包，且接口物理层 CRC/errors 清零时，问题通常在 **CPU Defend 防攻击策略**丢弃了超限的 ICMP 报文。

## 诊断链路（按顺序）

### ① 排除物理层

```bash
dis interface | include CRC|error|overrun|ignored
```

全 0 = 物理层干净 → 排除 → 继续往下。

### ② 查 CPU 利用率

```bash
dis cpu-usage
```

看 5 秒/1 分钟/5 分钟平均值。关注：非 idle 进程中谁占比最高（如 DHCP、OS、SOCK）。正常情况下 OS + idle 应占绝大多数。

### ③ 查 CPU Defend 丢包统计

```bash
dis cpu-defend statistics mcu
```

输出格式：

```
Packet Type             Pass(Packet/Byte)   Drop(Packet/Byte)  Last-dropping-time
icmp                             23648555              717856  2026-07-07 15:19:01
```

- **Pass** — CAR 放行并交给 CPU 处理的报文
- **Drop** — CAR 因超限丢弃的报文
- **Last-dropping-time** — 最近一次丢包时间（如果就是刚才，说明正在发生）

重点关注 `icmp`、`tcp`、`dhcp-*`、`ttl-expired` 等条目。Drop > 0 + 最近丢包时间很近 = 该类型报文在丢。

### ④ 查 ICMP 详细统计

```bash
dis icmp statistics
```

输出包含 Input/Output 两个方向，按 ICMP 类型（echo、dest unreachable、time exceeded 等）分类：

- `Input echo` 高 → 有人在大量 ping 这台交换机
- `Output echo reply` 应与 Input echo 一致（每个 ping 都回了）
- `Output time exceeded` 高 → 大量 traceroute 经过

### ⑤ 确认管理 IP 所在接口

```bash
dis ip interface brief | include <IP>
```

通常管理 IP 绑定在 Vlanif 上。确认接口状态和所属 VRF。

### ⑥ 找 ICMP 来源（下联交换机抓包）

华为 S12700 本身没有「哪个源 IP 在刷 ICMP」的直接命令，需要在下联接入交换机上做端口镜像抓包：

```bash
# 接入交换机上
observe-port 1 interface GigabitEthernet0/0/24    # 镜像目的口
interface GigabitEthernet0/0/1                     # 连接核心的上联口
  port-mirroring to observe-port 1 inbound
```

抓包 filter: `icmp and dst host 100.90.2.1`

## 常见 CPU Defend 丢包类型

| Packet Type | 含义 | 高频率时的可能原因 |
|------------|------|-------------------|
| `icmp` | 所有 ICMP（echo、redirect、unreachable、ttl-expired） | 监控系统持续 ping、traceroute 扫描 |
| `tcp` | TCP SYN/ACK/FIN/RST punt 到 CPU | SSH/Telnet 暴力尝试、SNMP over TCP |
| `dhcp-request-first` | DHCP Discover 首次请求 | DHCP 泛洪攻击或广播域太大 |
| `dhcp-server` | DHCP Offer/ACK 回复 | 大量 DHCP 交互 |
| `ttl-expired` | TTL 耗尽产生的 ICMP Time Exceeded | 大量 traceroute 经过 |
| `arp-miss` | ARP Miss（CPU 需要处理未知 ARP） | 大广播域 + 大量设备 |
| `igmp` | IGMP 协议报文 | 组播接收端密集 |
| `stp` | STP BPDU | 大量接入交换机或 STP 拓扑变化 |

## 常见误判

### ❌ 「DHCP 占 5% CPU + ICMP 丢包 → DHCP 导致 ICMP 丢」

**错。** CPU Defend 表中每个 packet-type 有独立的 CAR 通道，DHCP 和 ICMP 互相独立。DHCP 占 CPU 是**独立问题**，不参与 ICMP 丢包的因果链。正确做法：分别排查 ICMP 丢包来源和 DHCP 异常来源，不要混在一起。

### ❌ 「ICMP drop 多 → 调高 CAR 阈值」

调高 CAR 阈值只是**让更多 ICMP 进入 CPU**，如果 ICMP 量真的很大（如 1900 万次 echo request），调高后 CPU 会被打满。应该先**查来源**：是谁在大量发 ICMP？正常的监控可以调整频率；异常的扫描应该封堵。

### ❌ 「接口 error=0 + CRC=0 → 肯定不是设备问题」

物理层干净只排除了一层问题。CPU Defend 丢包、路由黑洞、ACL deny、VRF 隔离等都可能导致丢包而物理层完全正常。**物理层干净 ≠ 上层没问题**。

## 与 Cisco 对比

| | Huawei VRP | Cisco IOS-XE |
|---|---|---|
| CPU 利用率 | `dis cpu-usage` | `show processes cpu sorted` |
| CPU 防攻击统计 | `dis cpu-defend statistics mcu` | `show platform hardware fed ... cpu policer` |
| ICMP 统计 | `dis icmp statistics` | `show ip traffic \| begin ICMP` |
| 找丢包接口 | `dis interface \| include error` | `show interface \| include error\|CRC` |

## 解法

| 优先级 | 动作 | 适用场景 |
|:---:|------|---------|
| 🔴 | 找到 ICMP 来源 → 调整监控频率 / 封堵扫描 | 大量正常 ping 或扫描器 |
| 🟡 | 调高 ICMP CAR 阈值 | 合法 ICMP 量大但 CPU 有余力 |
| 🟢 | 做 VRF 隔离管理网段 | 管理 IP 与业务流量混在同一路由表 |
