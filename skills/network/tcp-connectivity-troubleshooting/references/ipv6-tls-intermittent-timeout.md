# IPv6 TLS Intermittent Timeout Diagnosis

**Symptom**: TCP 3-way handshake succeeds, but TLS handshake (Server Hello) intermittently times out. IPv4 to the same URL always works. Affects a specific client/host but not others.

## Decision Tree

```
TCP connects, TLS intermittently times out on IPv6?
  │
  ├─→ IPv4 to same URL always works?
  │     └─→ YES: Problem is IPv6-specific. Continue.
  │     └─→ NO:  Problem is server-side or general network. Stop.
  │
  ├─→ STEP 1: ping6 PMTU sweep
  │     for size in 1300 1350 1380 1400 1420 1440 1460 1480 1500; do
  │         ping6 -c 2 -M do -s $size -W 3 <target>
  │     done
  │     └─→ Small OK, large "Packet too big" → PMTUD working, known bottleneck.
  │     └─→ Small OK, large NO RESPONSE → PMTUD black hole.
  │     └─→ ALL sizes OK → PMTUD NOT the issue. Skip to step 3.
  │
  ├─→ STEP 2: Confirm PMTUD with MTU reduction
  │     sudo ip link set dev eth0 mtu 1200
  │     └─→ Fixes it → PMTUD black hole confirmed.
  │     └─→ Still fails → PMTUD ruled out. Restore MTU to 1500.
  │
  ├─→ STEP 3: MTR to confirm path quality
  │     sudo mtr -6 <target>
  │     └─→ Packet loss → routing/ECMP issue. Multiple traceroute6 to compare paths.
  │     └─→ No loss → path is clean. Problem is above L3.
  │
  ├─→ STEP 4: Check DNS / backend count
  │     dig AAAA <hostname> +short
  │     └─→ Multiple addresses → test each individually; find bad backend.
  │     └─→ Single address → not backend imbalance. Continue.
  │
  ├─→ STEP 5: tcpdump to inspect TLS flows
  │     tcpdump -i eth0 -nn -s0 -w /tmp/v6_tls.pcap 'host <target> and port 443' &
  │     for i in $(seq 1 10); do curl -6 -m 8 ...; done
  │     tshark -r /tmp/v6_tls.pcap -Y "tls.handshake.type==1 or tls.handshake.type==2"
  │     └─→ Failed flows: Client Hello sent, NO Server Hello back.
  │         Check for TCP retransmissions of Client Hello → suggests packet drop.
  │         Check for RST after Client Hello → security device blocking.
  │
  ├─→ STEP 6: Check conntrack (Linux)
  │     wc -l /proc/net/nf_conntrack
  │     grep -c '<target_prefix>' /proc/net/nf_conntrack
  │     dmesg | grep -i "nf_conntrack.*table full"
  │     └─→ Table near limit → conntrack overflow causing intermittent drops.
  │
  └─→ Remaining suspects when all above are clean:
        • Security device doing TLS inspection on IPv6 path (bug or overload)
        • Stateful firewall with per-flow limits on IPv6
        • Network device with defective IPv6 TCP segment reassembly
```

## Key Differentiators

| Hypothesis | Quick Test | Confirm | Rule Out |
|------------|-----------|---------|----------|
| PMTUD black hole | ping6 sweep | Small OK, large no response | MTU 1200 fixes it |
| ECMP bad path | Multiple traceroute6 | Different paths, one shows loss | Paths identical |
| Backend imbalance | dig AAAA | Multiple IPs, test each | Single AAAA record |
| Conntrack overflow | wc -l /proc/net/nf_conntrack | Near limit, dmesg errors | Count << limit |
| Security device | tcpdump → RST after Client Hello | RST with specific TTL pattern | No RST, just silence |

## Real-World Case (IT-44267387)

- Devbox `n37-066-132`, eth0 IPv6 `fdbd:dc01:ff:310:.../128`, MTU 1500
- Target: `xpa.bytedance.net` → `fdbd:dc05:fe:100b::1` (single AAAA)
- IPv4 (`10.8.5.205`) always 200 OK; IPv6 intermittent TLS timeout (~40% failure)
- traceroute6 all stars; MTR no loss
- MTU reduced to 1200 → did NOT fix (PMTUD ruled out)
- Root cause unresolved; workaround was disabling IPv6 on eth0
