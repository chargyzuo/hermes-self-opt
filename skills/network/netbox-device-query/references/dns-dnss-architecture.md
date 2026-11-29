# DNSS Architecture & DNS Gap

The corporate DNS infrastructure and its relationship to NetBox IPAM.

## Architecture

- **DNSS** = ~220 Dell PowerEdge Linux servers (R250/R440/R450/R660) deployed globally
- NetBox device role: `DNSS` (slug: `dnss`)
- Software: **dnsdist** (PowerDNS DNS load balancer), not BIND
- Local resolver VIP: `100.80.128.1` — load-balances across backend DNSS servers
- Fetched via: `dig @<DNSS_IP> -x <IP>` or `dig @<DNSS_IP> <hostname>`

## Key Operational Commands

```bash
dnsdist -e "showServers()"       # Query/drop stats per backend
dnsdist --check-config            # Validate dnsdist.conf
systemctl restart dnsdist         # Graceful restart
```

Config file: `/etc/dnsdist/dnsdist.conf`
Hijack domains: `/etc/dnsdist/HijackDomains.lua`

## SOP Reference

飞书文档: 「OSC-Tier2-SOP-站点Local DNS 恢复操作SOP」
- Token: `ErgmdU7zWonVMbxEqnkcvxoqnKf`
- Owner: 李志康 / 李喆
- Covers: health check (`showServers()`), config check, restart, escalation

## DNS Gap with NetBox

| NetBox IPAM | DNSS/DNS |
|---|---|
| ~110k IP records | Most BMS STATIC IPs have NO PTR |
| MAC stored in `description` | No hostname → IP mapping |
| Site resolved via prefix | No auto-sync from IPAM |

BMS static IPs (role `STATIC` in NetBox) registered via IPAM are NOT automatically reflected in DNS. DNS records (PTR/A) are managed separately — likely in a dnsdist zone config or via an external DNS management platform.

## WebSSH Caveat

The NetBox WebSSH proxy (`https://netbox.bytedance.net/ssh/<b64_ip>`) only works for **network switches** (Cisco IOS-XE, Huawei VRP, Arista EOS). It does NOT work for Linux servers — DNSS boxes will return empty output via the switch MCP. For DNS operations on a DNSS host, direct SSH access is required.

## Finding DNSS Servers by Site

```bash
# In NetBox: list DNSS devices near a site
curl -sS -H "Cookie: $COOKIE" \
  "https://netbox.bytedance.net/api/dcim/devices/?role_id=81&site=<SITE_SLUG>"

# Role ID 81 = DNSS. Use site_id=656 for CNSHA22 (上海漕河泾中心C栋)
# If no DNSS at the exact site, use the same region (上海市 has 24 DNSS devices)
```
