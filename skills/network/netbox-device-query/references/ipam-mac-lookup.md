# IPAM Terminal MAC → IP Lookup

NetBox stores terminal/endpoint static IP+MAC bindings in IPAM (`/api/ipam/ip-addresses/`), not in dcim/devices. ~110k IP records as of July 2026.

## Record Structure

```
{
  "address": "10.71.64.149/25",       // IP with CIDR — the key output
  "description": "C0:BA:1F:04:C4:03", // MAC address (see formats below)
  "status": {"value": 1, "label": "Active"},
  "role": {"value": null, "label": "STATIC"},  // STATIC or DHCP_RESERVED
  "family": {"value": 4, "label": "IPv4"},
  "site": null,                        // ⚠️ ALWAYS null for terminal records
  "tenant": null,
  "interface": null,                   // Usually null for terminal records
  "owner": "user@bytedance.com",       // Email of person who assigned the IP
  "department": "",
  "vrf": null,
  "custom_fields": {"IP Owner": null}
}
```

## Resolving Site (Prefx Lookup)

**The `site` field on IP address records is ALWAYS null for terminal/endpoint entries.** Site info lives on the prefix that contains the IP. Use `/api/ipam/prefxes/?contains=<IP>` to resolve it:

```python
# Extract bare IP (strip CIDR)
ip = "10.71.64.149".split('/')[0]

r = session.get(
    'https://netbox.bytedance.net/api/ipam/prefxes/',
    params={'contains': ip, 'limit': 100}, timeout=15
)
prefxes = r.json()['results']

# Pick the most specifc prefx (longest mask)
best = max(prefxes, key=lambda p: int(p['prefx'].split('/')[1]))

site = (best.get('site') or {}).get('name', '')          # e.g. "上海漕河泾中心C栋"
region = (best.get('site', {}).get('region') or {}).get('name', '')  # e.g. "上海市"
vlan_vid = (best.get('vlan') or {}).get('vid', '')       # e.g. 115
prefx_role = (best.get('role') or {}).get('name', '')    # e.g. "非IT管理的BMS"
```

This returns the most specifc containing prefx (e.g. `10.71.64.128/25`), not the aggregate (`10.0.0.0/8`). The site typically appears at the `/25` or `/18` level.

## DNS

NetBox v2.5 has **no DNS module** — no zone/record management, no PTR integration.

### Corporate DNS: DNSS (dnsdist)

The internal DNS infrastructure is called **DNSS** — ~220 Dell PowerEdge Linux servers (R250/R440/R450/R660) deployed across all regions, grouped under NetBox device role `DNSS` (slug: `dnss`). They run **dnsdist** (PowerDNS DNS load balancer), not BIND.

The local resolver `100.80.128.1` is a VIP that load-balances across backend DNSS servers.

Key dnsdist operational commands (on a DNSS host):
```bash
dnsdist -e "showServers()"       # Show query/drop stats per backend
dnsdist --check-config            # Validate config before restart
systemctl restart dnsdist         # Restart service
```

SOP document: 「OSC-Tier2-SOP-站点Local DNS 恢复操作SOP」(飞书 token `ErgmdU7zWonVMbxEqnkcvxoqnKf`)

### DNS Availability for Terminal IPs

**BMS STATIC IPs generally do NOT have PTR records** — the `10.71.64.128/25` prefix at CNSHA22 has no reverse DNS entries for any IP in the subnet. DNS records (forward/PTR) are managed separately from NetBox IPAM; static IP assignments registered in NetBox are NOT automatically synced to DNS.

To query DNS for a specific IP from a DNSS server:
```bash
dig @<DNSS_IP> -x <IP>
```

### Caveat: DNSS Server Access

The NetBox WebSSH proxy (`/ssh/<b64_ip>`) only supports network switches (Cisco/Huawei/Arista), NOT Linux servers. To run commands on a DNSS host (e.g. for `dig` or `dnsdist`), you need direct SSH access or an alternative remote execution path.

## Description Field Formats

Two common patterns for the `description` field:

| Format | Example |
|--------|---------|
| Pure MAC | `C0:BA:1F:04:C4:03` |
| Hostname:MAC | `neon-debian12-5:04-64-FA-10-CC-FB` |

Both are searchable via `?q=<MAC>`. The API's full-text search (`q=`) matches against `description`, so colon-separated MAC format works for both patterns.

## Role Values

| Role | Meaning |
|------|---------|
| `STATIC` | Manually assigned static IP |
| `DHCP_RESERVED` | DHCP reservation |

## Helper Script

```bash
# Path: /Users/bytedance/script/NetDevOps_Byte/tasks/netbox_mac_lookup.py

# Single MAC
python3 netbox_mac_lookup.py C0:BA:1F:04:C4:03

# Batch
python3 netbox_mac_lookup.py AA:BB:CC:DD:EE:FF 11:22:33:44:55:66

# From stdin (one per line)
cat macs.txt | python3 netbox_mac_lookup.py
```

The script auto-loads SSO cookies from `sso_state.json` (same directory). Output includes:

| Field | Source |
|-------|--------|
| MAC | Normalized from input |
| IP/CIDR | IPAM `address` field |
| Status | IPAM `status.label` |
| Role | IPAM `role.label` (STATIC / DHCP_RESERVED) |
| Site + Region | Resolved via `/api/ipam/prefixes/?contains=<IP>` |
| VLAN | From most specific prefix |
| Prefix role | From most specific prefix (e.g. "非IT管理的BMS") |
| Owner | IPAM `owner` field (email) |

## Raw API Query

```bash
curl -sS -H "Cookie: $(cat /tmp/netbox_cookie_str.txt)" \
  "https://netbox.bytedance.net/api/ipam/ip-addresses/?q=C0:BA:1F:04:C4:03"
```

With Python requests:

```python
import requests, json

with open('sso_state.json') as f:
    state = json.load(f)

s = requests.Session()
for c in state['cookies']:
    s.cookies.set(c['name'], c['value'])

r = s.get('https://netbox.bytedance.net/api/ipam/ip-addresses/',
          params={'q': 'C0:BA:1F:04:C4:03', 'limit': 100}, timeout=15)

for item in r.json()['results']:
    print(f"{item['description']} → {item['address']} [{item['status']['label']}]")
```
