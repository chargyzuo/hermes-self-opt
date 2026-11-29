---\nname: netbox-device-query\ndescription: Query NetBox for device info by name, management IP, or IPAM IP address. MAC→IP terminal lookup with site resolution via prefix API. Read-only (GET only). Returns management IP, model, site, rack, serial, status, and more.\ncategory: network\n---

# NetBox Device Query

Query production NetBox (https://netbox.bytedance.net/, v2.5) for device information. **ALL OPERATIONS READ-ONLY — GET requests only. NEVER POST/PUT/PATCH/DELETE.**

## Authentication

NetBox uses SSO-based auth. The canonical credential file is `sso_state.json` (Playwright storage state), NOT `/tmp/netbox_cookie_str.txt` (often stale).

**Preferred approach — use `get_device_ip.py` instead of raw curl:**

```bash
cd /Users/bytedance/script/NetDevOps_Byte/tasks
python3 get_device_ip.py "DEVICE_NAME"
```

This script handles cookie loading, API call, and fallback to HTML scraping automatically. Returns the `managementip` value directly.

**If using curl/requests directly**, load cookies from `sso_state.json` with Python `requests.Session` — the file contains cookies for both `sso.bytedance.com` (SSO session) and `netbox.bytedance.net` (Django session). The Django sessionid expires same-day (18:10 local). If you get 403, the SSO session needs refresh.

**SSO refresh:** see `references/sso-auth.md` for the complete refresh workflow, cookie locations, and pitfalls.

## Query Methods

### 1. By Device Name (exact)

```bash
curl -sS -H "Cookie: $COOKIE" \
  "https://netbox.bytedance.net/api/dcim/devices/?name=<NAME>"
```

### 2. By Device Name (fuzzy, using `q`)

```bash
curl -sS -H "Cookie: $COOKIE" \
  "https://netbox.bytedance.net/api/dcim/devices/?q=<PARTIAL_NAME>"
```

**⚠️ Name suffix mismatch**: User-supplied device names may have extra suffixes not in NetBox (e.g. `DSW01z` vs NetBox `DSW01`). `get_device_ip.py` does exact matching only — if it returns nothing, fall back to direct API call with `q=` using a shortened name.

### 3. By Management IP

```bash
curl -sS -H "Cookie: $COOKIE" \
  "https://netbox.bytedance.net/api/dcim/devices/?managementip=<IP>"
```

### 4. Reverse Lookup by IP Address (IPAM)

Find which device an IP belongs to:

```bash
curl -sS -H "Cookie: $COOKIE" \
  "https://netbox.bytedance.net/api/ipam/ip-addresses/?q=<IP>"
```

Then extract `interface.device.name` from results.

### 5. By MAC Address (Terminal IPAM Lookup)

Find the static IP assigned to a terminal/endpoint by its MAC address. MAC is stored in the `description` field of IPAM IP address records.

```bash
curl -sS -H "Cookie: $COOKIE" \
  "https://netbox.bytedance.net/api/ipam/ip-addresses/?q=<MAC>"
```

Or use the helper script:

```bash
cd /Users/bytedance/script/NetDevOps_Byte/tasks
python3 netbox_mac_lookup.py <MAC>

# Batch from file (one MAC per line)
cat macs.txt | python3 netbox_mac_lookup.py
```

MAC format: colon-separated (`C0:BA:1F:04:C4:03`), case-insensitive. Returns `address`, `status`, `role`, `description`, `site`, `tenant`.

**IPAM record roles** for terminal endpoints: `STATIC` (manually assigned), `DHCP_RESERVED` (DHCP reservation). The `description` field may be a pure MAC or a `hostname:MAC` format.

### 6. By Other Fields

All supported query params on `/api/dcim/devices/`:
- `serial`, `asset_tag`, `model`
- `site_id`, `site`, `region`, `rack_id`, `position`
- `device_type_id`, `role_id`, `role`, `manufacturer_id`, `manufacturer`
- `department_id`, `platform_id`, `status`, `priority`
- `mac_address`, `has_primary_ip`
- `tenant_id`, `tag`

## Key Return Fields

| Field | Description |
|---|---|
| `name` | Device name |
| `managementip` | Management IP (custom field) |
| `primary_ip4/6` | Primary IP (standard field, often null) |
| `device_type.model` | Hardware model |
| `device_role.name` | Role (Access Switch, etc.) |
| `device_department.name` | Department |
| `site.name` | Site name |
| `rack.name` | Rack name |
| `position` | Rack U position |
| `serial` | Serial number |
| `asset_tag` | Asset tag |
| `status.label` | Status (Active, Planned, etc.) |
| `platform.name` | OS platform (Huawei, Arista, etc.) |

## IPAM IP Address Return Fields (Terminal Lookup)

For MAC/IP queries against `/api/ipam/ip-addresses/`:

| Field | Description |
|---|---|
| `address` | IP address with CIDR (e.g. `10.71.64.149/25`) |
| `description` | MAC address, or `hostname:MAC` |
| `status.label` | Active / Reserved / Deprecated |
| `role.label` | STATIC, DHCP_RESERVED, etc. |
| `owner` | Email of person who assigned the IP |
| `site.name` | **Always null for terminal records** — resolve via prefix instead |
| `tenant.name` | Tenant name (may be null) |
| `interface` | Assigned interface object (may be null for terminal records) |
| `family.label` | IPv4 / IPv6 |

### Resolving Site for Terminal IPs

Since `site` on the IP record is null, derive it from the containing prefix:

```
GET /api/ipam/prefixes/?contains=<bare_IP>
```

Pick the prefix with the longest mask — that's the most specific one holding the site and VLAN data. Full workflow in `references/ipam-mac-lookup.md`.

## Common Query Patterns

**Get device detail (single device):**
```
/api/dcim/devices/?name=<EXACT_NAME>
```
Returns `count` and `results[]`. If count=1, extract `results[0]`.

**Get device by ID:**
```
/api/dcim/devices/<ID>/
```
Returns single device object directly (no pagination wrapper).

**List devices at a site:**
```
/api/dcim/devices/?site=<SITE_NAME>&limit=50
```

**Find switch by serial:**
```
/api/dcim/devices/?serial=<SERIAL>
```

**List all access switches at a site:**
```
/api/dcim/devices/?site=<SITE>&role=access-switch
```

## Workflow: Log into a Switch

**User's default expectation**: When the user says "登录交换机" or "登录到 <IP>", they mean — use the switch MCP (Netbox WebSSH proxy) to connect directly. This is the primary path; NetBox IP resolution is only needed when a device name (not IP) is given.

### Path A: Direct IP Provided

When the user gives an IP directly (e.g. "登录10.0.121.83"):

1. **Use MCP `switch_execute`** (preferred when MCP tools loaded):
   ```
   mcp_switch_switch_execute(ip="10.0.121.83", commands=["terminal length 0", "show version", "exit"])
   ```

2. **Python fallback** (always works regardless of MCP state):
   ```bash
   cd /Users/bytedance/mcp/switch && PYTHONPATH="" python3 -c '
   import sys; sys.path.insert(0, ".")
   import netbox_client_ro
   result = netbox_client_ro.execute_commands("IP", ["terminal length 0", "show version", "exit"], max_wait_time=15)
   print(result)
   '
   ```

### Path B: Device Name Provided

When the user gives a switch name (e.g. "登录UKLHR3-F03-C9500-CSW01"):

1. **Use MCP `switch_lookup` to resolve IP** (preferred):
   ```
   mcp_switch_switch_lookup(name="UKLHR3-F03-C9500-CSW01")
   ```
   Returns: `{name, ip, model, site, role, status}`

2. **Use MCP `switch_execute` with resolved IP** (same as Path A Step 1)

3. **Python fallback** (if MCP tools not loaded):
   ```bash
   cd /Users/bytedance/mcp/switch && PYTHONPATH="" python3 -c '
   import sys, json; sys.path.insert(0, ".")
   import netbox_client_ro
   # Resolve IP via NetBox
   import requests
   s = requests.Session()
   s.cookies.update(netbox_client_ro.get_cookies_from_state())
   r = s.get("https://netbox.bytedance.net/api/dcim/devices/", params={"name": "DEVICE_NAME"}, timeout=10)
   ip = r.json()["results"][0]["managementip"]
   # Execute commands
   result = netbox_client_ro.execute_commands(ip, ["terminal length 0", "show version", "exit"])
   print(result)
   '
   ```

### Path C: Reverse Lookup (IP → Device Info)

```
mcp_switch_switch_reverse_lookup(ip="10.81.33.1")
```

Returns device name, model, site, role — useful for identifying unknown IPs.

### MCP Tools Summary

| Tool | Input | Output |
|------|-------|--------|
| `switch_lookup` | Device name (exact or fuzzy) | `{name, ip, model, site, role, status}` |
| `switch_reverse_lookup` | Management IP | `{name, ip, model, site, role}` |
| `switch_execute` | IP + commands[] | Cleaned terminal output |

> **重要: MCP tools 优于 Python fallback**。当 MCP tools 加载后（`hermes mcp list` 确认 switch 为 ✓ enabled），优先使用 `mcp_switch_*` 工具，只有 MCP 不可用时才回退到 Python。

### Command Conventions

| Device Type | Disable Paging | Disconnect |
|-------------|---------------|------------|
| Cisco IOS-XE | `terminal length 0` | `exit` |
| Huawei VRP | `screen-length 0 temporary` | `quit` |
| Arista EOS | `terminal length 0` | `exit` |

### Common Failure Patterns

- **"探测到连接已切断 (触发了设备退出逻辑)"** — WebSSH connected but device terminated the session. Usually means the device doesn't exist in NetBox's proxy, SSH is refused, or the device type is unsupported.
- **HTTP 401** — SSO cookies expired. Run save_auth.py or use the SSO refresh workflow (see `references/sso-auth.md`).
- **SSO state file not found** — `sso_state.json` is missing from `/Users/bytedance/mcp/switch/`. Run save_auth.py to regenerate it.
- **Cookie location mismatch** — `save_auth.py` writes to `tasks/sso_state.json` but the switch MCP reads from `mcp/switch/sso_state.json`. After refresh: `cp tasks/sso_state.json mcp/switch/sso_state.json`.

**Cisco-specific:**
- Use `terminal length 0` (not `screen-length 0 temporary` — that is Huawei).
- Use `exit` to disconnect (not `quit` — that is Huawei for switch context).
- Common diagnostic commands for power issues: see `references/cisco-power-diagnostics.md`.

## Pitfalls

- `primary_ip4` is often `null` — use `managementip` field instead
- `interfaces` count on list endpoint is often 0 — use `/api/dcim/interfaces/?device_id=<ID>` to see interfaces
- IPAM reverse lookup: use `/api/ipam/ip-addresses/?q=<IP>` (the `q` param does partial match on address)
- **MAC → IP lookup**: MAC addresses for terminal/endpoint static bindings are stored in the `description` field of `/api/ipam/ip-addresses/`, NOT in a dedicated MAC field. Use `?q=<MAC>` (colon-separated format) — the `q` full-text search matches the description field.
- IPAM `description` field has two formats: pure MAC (`C0:BA:1F:04:C4:03`) or hostname:MAC (`neon-debian12-5:04-64-FA-10-CC-FB`). Both are searchable via `q=`.
- **IPAM `site` is always null for terminals** — do NOT expect site name on the IP record itself. Resolve via `/api/ipam/prefixes/?contains=<bare_IP>`, taking the most specific prefix (longest mask). The `netbox_mac_lookup.py` script does this automatically.
- **No DNS in NetBox** — v2.5 has no DNS module. Internal DNS may not have PTR records for BMS/STATIC IPs. DNS lookups require a separate platform (Infoblox, CoreDNS, etc.).
- Site names with Chinese characters must be URL-encoded in curl, or use `site_id` (numeric) instead
- The API uses pagination with `limit` and `offset`; default limit is 50
- **SSO cookie expiration**: The `netbox.bytedance.net` Django `sessionid` expires same-day at 18:10. When expired, all NetBox API calls return 403. The SSO cookies (`sso.bytedance.com`) last ~1 week. See `references/sso-auth.md` for the refresh workflow.
- **Cookie location mismatch**: SSO refresh writes to `tasks/sso_state.json`, but the switch MCP reads from `mcp/switch/sso_state.json`. After refresh, copy the file: `cp tasks/sso_state.json mcp/switch/sso_state.json`.
- **`save_auth.py` `input()` pitfall**: The original SSO login script uses `input()` which fails in Hermes (EOFError). Use the file-signal variant or run outside Hermes. See `references/sso-auth.md`.
- **Always show where the IP came from**. When logging into a switch, explicitly state the NetBox query that yielded the managementip. Never use an IP without showing its source — the user needs to see the chain: device name → NetBox → managementip → login.

## Data Scale (June 2026)

- 44,606 devices
- 55,168 interfaces
- 959 sites
- 5,863 racks
- 457 device types

## Supporting Files

- `references/sso-auth.md` — SSO cookie architecture, refresh workflow, `save_auth.py` pitfalls, cookie sync between locations, and `get_device_ip.py` usage.
- `references/ipam-mac-lookup.md` — IPAM terminal MAC→IP lookup details: record structure, script usage, role values, description field formats.
- `references/dns-dnss-architecture.md` — DNSS/dnsdist architecture, operational commands, SOP pointer, DNS gap with NetBox IPAM, WebSSH caveat.
