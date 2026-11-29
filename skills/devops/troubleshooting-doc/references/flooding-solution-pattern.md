# 泛洪故障的解法模式 — 分离 > 限速

## 核心原则

**限速 = 概率性丢包，分流 = 确定性阻断。**

当一个端口/交换机/CPU 被大量异常泛洪流量淹没时，限速方案（storm-control、CoPP policer）的问题在于：

```
废包（99%） + 合法包（1%）
        ↓
  限速到 X pps
        ↓
超 X 时随机/尾部丢包 → 废包和合法包 indiscriminately 被丢
        ↓
只要废包量 >> 合法包量，合法包大概率被丢 → 没解决问题
```

## 正确思路的决策树

```
              你能精确匹配故障流量吗？
                    │
       ┌────────────┼────────────┐
       │ 是                    │ 否
       ▼                       ▼
  知道故障设备的源 MAC？    知道流量的目的特征？
       │                       │
  ┌────┴────┐           ┌──────┴──────┐
  │ 是      │ 否        │ 是          │ 否
  ▼         ▼           ▼             ▼
源 MAC    源 MAC      目的 MAC       两个都
ACL       不固定      可预测         不知道
(入口       ↓          (well-known    ↓
Drop)    shutdown     组播MAC等)     抓包找 pattern
         端口          ↓             → 拆 VLAN
         或           L2 Black      (治本)
         拆 VLAN      Hole (静态
                      MAC 黑洞)
```

## 两种正确解法对比

### 源 MAC ACL（入口 Drop）

**适用条件：** 故障设备数量少、MAC 固定、连接在已知端口。

```cisco
mac access-list extended BLOCK-EVIL
 deny host 6827.1983.860e any
 deny host 0491.62d7.d182 any
 permit any any

interface Gi4/0/33
 mac access-group BLOCK-EVIL in
```

**作用位置：** ASIC 入口（Data Plane 最前端）— 帧进入交换机的第一个瞬间就被判死刑。

**优点：** 零 CPU、零 fabric 带宽、合法流量零影响。

### L2 Black Hole（静态 MAC 黑洞）

**适用条件：** 故障流量类型已知（如 IPv6 well-known 组播的目的 MAC），但源分散在几百个端口。

```cisco
mac address-table static 3333.0000.00fb vlan 2218 interface Gi7/1
```

**作用位置：** ASIC MAC 表查找阶段 — 把「不认识所以 punt」变成「认识了所以硬件转发到死口」。

**优点：** 零 CPU、单点配置（核心交换机）、不影响其他 MAC 的转发。

## 为什么 MLD Snooping / IGMP Snooping 不是这个场景的解药

MLD/IGMP snooping 只约束 **scope > link-local** 的 solicited 组播。mDNS（ff02::fb）、ND（ff02::1/::2）、SSDP（ff02::c）等 link-local 组播在 RFC 4541 中明确**不受 snooping 管辖**——它们的设计意图就是本地链路泛洪。开启 snooping 只会额外增加 CPU 处理开销。

## 为什么 storm-control 在端口上看起来合理但实际不够

storm-control 是 per-port 限速。一台摄像头发广播的速率可能低于 2%，但 6 台 × 各自 < 2% 的聚合总量可能压垮上联的 control plane。这是「用局部约束对抗全局问题」的失效模式。

## 来源

- London C9300 案例（源 MAC ACL）
- 2960 IPv6 组播案例（L2 Black Hole）
- 印哥方法论：「别跟废包抢同一个资源」
