---
name: macos-vpn-dns-architecture
description: >-
  Diagnose how corporate VPNs (FeiLian/SealSuite/CorpLink, SentinelOne, or
  any NEFilterDataProvider/NEPacketTunnelProvider VPN) implement split-tunnel
  DNS and routing on macOS. Covers DNS proxy behavior, SupplementalMatchDomains,
  per-domain resolvers, SystemConfiguration, scutil, system extensions, routing
  table analysis, and configuration file discovery.
trigger:
  - User asks how a macOS VPN handles DNS routing (which domains go through tunnel)
  - User wants to understand why certain domains resolve to internal vs public IPs
  - User wants to add a custom domain to go through tunnel DNS (or understand why they can't)
  - Investigating a corporate VPN's split-tunnel / 极速模式 / speed mode behavior
  - Debugging why a domain resolves differently than expected with VPN active
tags:
  - macos
  - vpn
  - dns
  - split-tunnel
  - network-extension
  - feilian
  - corplink
  - sealsuite
---

# macOS VPN DNS Architecture Diagnosis

## Overview

Corporate VPNs on macOS (especially content-filter-style VPNs like ByteDance FeiLian / SealSuite / CorpLink) implement split-tunnel DNS differently from consumer tools like Clash or Surge. They use **macOS Network Extension APIs** — typically a combination of:

- **NEFilterDataProvider** — intercepts data flows (L4/L7 filtering)
- **NEFilterPacketProvider** — intercepts IP packets (L3 filtering, creates utun interfaces)
- **NEDNSSettingsManager** — sets per-domain DNS resolver rules via SystemConfiguration

The DNS proxy runs in-process within the network extension, not as a standalone service.

## Investigation Workflow

### 1. Check DNS resolver configuration

```bash
scutil --dns
```

Look for:
- **Supplemental resolvers** (resolver #1, #4, etc.) — these are added by the VPN via `NEDNSSettings`
- `domain: bytedance.net` entries — VPN-registered per-domain DNS
- `nameserver[0]: 127.0.0.1` — the DNS proxy address
- **Fallback resolvers** — the normal system DNS (e.g., `192.168.1.1` via en0)

**Key detail**: The `SupplementalMatchDomains` array (visible via scutil) controls which domain suffixes macOS routes to the proxy.

### 2. Inspect the VPN's SystemConfiguration DNS state

```bash
scutil
> get State:/Network/Service/utun4/DNS
> d.show
```

This reveals:
- `ServerAddresses` — DNS proxy address(es)
- `SupplementalMatchDomains` — which domain suffixes are handled
- `SearchDomains` — search domains pushed by VPN

### 3. Identify the VPN's system extension

```bash
systemextensionsctl list
```

Look for:
- `com.apple.system_extension.network_extension` entries
- Bundle ID and team ID (e.g., `com.byteplus.sealsuite.networkextension` / `L5HCL383AF`)
- Provider classes: `NEFilterDataProvider`, `NEFilterPacketProvider`, `NEPacketTunnelProvider`, `NEDNSProxyProvider`

**Architecture insight**: Content-filter VPNs (NEFilterDataProvider + NEFilterPacketProvider) create TUN interfaces internally via the framework, which appear as `utunX` with private IPs. Traditional tunnel VPNs expose NEPacketTunnelProvider directly.

### 4. Check TUN interfaces and routing

```bash
ifconfig | grep -A5 'utun\|tun'
netstat -rn -f inet | grep utunX
```

Look for:
- Private IP assignment on TUN (e.g., `10.200.171.165` on utun4)
- Internal IP ranges routed through TUN (e.g., `10.0.0.0/8` ranges)
- Absence of virtual IP mapping (no `198.18.0.0/16` — that's Clash/Surge, not corporate VPNs)

### 5. Test the DNS proxy behavior

```bash
dig +short domain.com @127.0.0.1
```

Test three categories:
- **Known internal domain** (e.g., `fe.bytedance.net`) → should return `10.x.x.x` (internal IP)
- **Known public-but-proxied domain** (e.g., `github.com`) → may return internal proxy IP (e.g., `30.100.0.60`)
- **Pure public domain** (e.g., `baidu.com`, `example.com`) → should return real public IP (forwarded upstream)

**What this reveals**: The DNS proxy has an internal domain rule list. Domains it recognizes return internal IPs; everything else gets forwarded to upstream DNS.

### 6. Find VPN configuration files

Common locations:

| VPN Type | Config Location |
|---|---|
| SealSuite/FeiLian/CorpLink | `~/Library/Application Support/CorpLink/config.json` |
| Preferences | `~/Library/Preferences/com.bytedance.feilian.plist` |
| Network Extension bundle | `/Library/SystemExtensions/<UUID>/com.byteplus.sealsuite.networkextension.systemextension/` |
| Per-app preferences | `~/Library/Preferences/com.byteplus.*.plist` |

```bash
# Discover config files
find ~/Library -maxdepth 4 -name "config.json" -path "*CorpLink*" 2>/dev/null
find /Library ~/Library -name "*fei*" -not -path "*/CrashReporter/*" 2>/dev/null
```

### 7. Check for `/etc/resolver/` (user-configurable per-domain DNS)

```bash
ls -la /etc/resolver/
cat /etc/resolver/yourdomain.com  # if it exists
```

If the user wants to add a custom domain to go through VPN's DNS proxy, this is the mechanism. But see pitfalls.

## How Split-Tunnel DNS Works (FeiLian/SealSuite)

```
App query fe.bytedance.net
        │
        ▼  macOS SystemConfiguration
        │  SupplementalMatchDomains: [bytedance.net]
        │  → routes to 127.0.0.1:53
        ▼
  DNS Proxy (in net extension process on 127.0.0.1:53)
  Internal rule table: [.bytedance.net, .bytedns.net, ...]
        │
  ┌── Matches → resolve via tunnel DNS → return real internal IP (10.x.x.x)
  │            → route table sends 10.x.x.x traffic to utunX
  │
  └── No match → forward to upstream public DNS → return real public IP
                → route table sends to en0 (default)
```

**Key distinction from Clash/Surge**: Corporate VPNs return **real internal IPs** (not virtual IPs). The routing table is pre-populated with massive internal IP ranges (e.g., entire `10.0.0.0/8`) pointing to the TUN interface. No user-space protocol stack needed.

## Pitfalls

### Cannot easily add custom domains

The DNS proxy's internal domain rule list is **server-side controlled**, not user-configurable. Even if you add a domain to `SupplementalMatchDomains` (via `/etc/resolver/` or `scutil`), the FeiLian DNS proxy at `127.0.0.1:53` will only forward unknown domains to **public DNS** — it won't resolve them through the tunnel DNS.

**Workarounds** (limited effectiveness):
1. Contact IT to add the domain to the VPN's server-side rule list
2. If the domain resolves to an IP that's already in the route table, DNS through public resolver is sufficient — traffic will still go through TUN based on IP
3. Use `/etc/resolver/yourdomain.com nameserver 127.0.0.1` if the DNS proxy DOES forward such queries through tunnel DNS (verify first)

### Multiple utun interfaces

macOS creates `utun0`–`utunN` for various services. The VPN's TUN is identifiable by:
- Having an IPv4 address (most utunX are IPv6-only)
- Being referenced in the routing table (`netstat -rn -f inet | grep utun`)
- Being listed in `scutil` as a service (`State:/Network/Service/utun4/`)

### DNS proxy is not visible to lsof

The DNS proxy runs inside the sandboxed network extension process. `lsof -i :53` may return nothing. Use `dig @127.0.0.1` testing to verify it's running.

## References

- See `references/feilian-dns-architecture-2026-07.md` for session-specific investigation transcript with actual scutil/dig/netstat output from FeiLian v3.3.14
