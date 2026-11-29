# FeiLian v3.3.14 DNS Split-Tunnel Architecture — Live Investigation (2026-07)

Probed on macOS 26.5 (Apple Silicon), FeiLian/SealSuite v3.3.14 (build 12295), system extension `com.byteplus.sealsuite.networkextension`.

## Key Finding: No Virtual IP Mapping

FeiLian does NOT use virtual IP mapping (198.18.0.0/16 like Clash/Surge). It uses **real internal IPs** returned via the tunnel DNS proxy, combined with a **massive routing table** covering the entire `10.0.0.0/8` private address space.

## DNS Resolver Configuration

```bash
$ scutil --dns
resolver #1
  nameserver[0] : ::1
  nameserver[1] : 127.0.0.1
  port     : 53
  if_index : 24 (utun4)
  flags    : Supplemental, Request A records, Request AAAA records
  order    : 102201

resolver #4
  domain   : bytedance.net
  nameserver[0] : ::1
  nameserver[1] : 127.0.0.1
  port     : 53
  if_index : 24 (utun4)
  flags    : Supplemental, Request A records, Request AAAA records
  order    : 102200

resolver #2  (fallback)
  nameserver[0] : 192.168.1.1
  if_index : 11 (en0)
```

The `SupplementalMatchDomains` was set to `[bytedance.net, <empty>]` via NEDNSSettings on the utun4 service.

## System Extension

```bash
$ systemextensionsctl list
--- network_extension ---
*   *   L5HCL383AF com.byteplus.sealsuite.networkextension (3.3.14)
        ProviderClasses:
          - com.apple.networkextension.filter-data → FilterDataProvider
          - com.apple.networkextension.filter-packet → FilterPacketProvider
```

## TUN Interface

```bash
utun4: flags=8051<UP,POINTOPOINT,RUNNING,MULTICAST> mtu 1280
    inet 10.200.171.165 --> 10.200.171.165 netmask 0xfffffe00
    inet6 fdbd:dc00:5ea1:1020::1a5
```

## DNS Proxy Behavior (probes to 127.0.0.1:53)

| Query | Result | Implication |
|---|---|---|
| `fe.bytedance.net` | `10.14.104.66` (a.i.bytedns.net) | Internal DNS, returns internal IP |
| `github.com` | `30.100.0.60` | FeiLian proxy recognizes and proxies this too |
| `baidu.com` | `111.63.65.247`, etc. | Forwarded to public DNS |
| `example.com` | `172.66.147.243`, `104.20.23.154` | Forwarded to public DNS |
| `corp.example.com` | (no result) | No special handling |

## Routing Table Pattern (excerpt)

```bash
$ netstat -rn -f inet | grep utun4 | head -20
default            utun4             UCSIg           # supplemental default
10/16              utun4             UCS             # entire 10.0.0.0/8
10.1/16            utun4             UCS
10.2/16            utun4             UCS
... (hundreds of 10.x.x.x /16 routes to utun4)
10.200.171.165     utun4             UH
172.217/19         utun4             UCS             # Google IPs go through tunnel
74.125/16          utun4             UCS             # More Google IPs
142.250            utun4             UCS
34.209/24          utun4             UCS             # AWS
104.18.33.60       utun4             UHS
...
```

## Config File Location

- Main config: `~/Library/Application Support/CorpLink/config.json` (JSON with escaped JSON strings)
- Preferences: `~/Library/Preferences/com.bytedance.feilian.plist` (only contains `vpn_mtu = 1360`)
- System extension bundles: `/Library/SystemExtensions/<UUID>/com.byteplus.sealsuite.networkextension.systemextension/`

## Internal Domain Rule Management

Domain rules are **server-side**. The `config.json` shows:
- `vpn_domain: "feilian-comp.bytedance.net"` — control server
- No `custom_domains`, `dns_rules`, or user-configurable DNS domain list
- Various VPN config entries (`vpn_split_only`, `vpn_auto_config`, `vpn_stable_config`) but none for custom DNS

## Adding Custom Domains — What Works and What Doesn't

**Doesn't work easily**: The DNS proxy's domain rule list is server-controlled. Adding a domain to macOS's resolver won't help if the FeiLian DNS proxy doesn't know to resolve it through tunnel DNS.

**Does work**: If the custom domain's IP is already in the VPN's route table (e.g., falls within `10.x.x.x` or known AWS ranges), just using the normal macOS `/etc/resolver/` entry pointing to any reachable DNS server is sufficient — traffic will go through TUN based on IP matching.
