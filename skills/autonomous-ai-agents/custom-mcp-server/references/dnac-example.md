# DNAC MCP Server — Reference Implementation

Complete FastMCP server wrapping Cisco DNA Center REST API. Demonstrates:
- Basic Auth → Bearer Token authentication with caching
- 10 GET-based tools with compact output
- Registration workflow with env vars

## Deployment

```bash
# 1. Save server
~/.hermes/mcp-servers/dnac_server.py

# 2. Register (non-interactive)
echo 'y' | hermes mcp add dnac \
  --command /Users/$(whoami)/.hermes/hermes-agent/venv/bin/python3 \
  --args /Users/$(whoami)/.hermes/mcp-servers/dnac_server.py

# 3. Set env vars (NOTE: VERIFY_SSL must be quoted string, not YAML boolean)
hermes config set mcp_servers.dnac.env.DNAC_BASE_URL "https://10.75.2.3"
hermes config set mcp_servers.dnac.env.DNAC_USERNAME "user"
hermes config set mcp_servers.dnac.env.DNAC_PASSWORD "pass"
hermes config set mcp_servers.dnac.env.DNAC_VERIFY_SSL '"false"'
hermes config set mcp_servers.dnac.env.PYTHONPATH ""
hermes config set mcp_servers.dnac.enabled true

# 4. Test
hermes mcp test dnac
```

## Server Source

Located at `~/.hermes/mcp-servers/dnac_server.py` on the deployment host. Features:

| Tool | Endpoint | Notes |
|------|----------|-------|
| `get_device_count` | `/dna/intent/api/v1/network-device/count` | Total managed devices |
| `get_devices` | `/dna/intent/api/v1/network-device` | Filter by hostname, platform, mgmt_ip |
| `get_device_detail` | `/dna/intent/api/v1/network-device/{id}` | Full detail by UUID |
| `get_interface_count` | `/dna/intent/api/v1/interface/count` | Total interfaces |
| `get_interfaces` | `/dna/intent/api/v1/interface` | Filter by device_id, status |
| `get_sites` | `/dna/intent/api/v1/site` | Site hierarchy |
| `get_network_health` | `/dna/intent/api/v1/network-health` | Score + category breakdown |
| `get_client_health` | `/dna/intent/api/v1/client-health` | Wired/wireless scores |
| `get_issues` | `/dna/intent/api/v1/issues` | Active/resolved alarms |
| `get_topology_links` | `/dna/intent/api/v1/topology/physical-topology` | Physical links |

## Auth Flow

```
Client (Hermes) → mcp_dnac_get_devices()
  → TokenManager.get()
    → cache hit? return cached token
    → cache miss?
      → POST /dna/system/api/v1/auth/token (Basic Auth: user:pass)
      → cache token with 300s TTL
  → GET /dna/intent/api/v1/network-device (X-Auth-Token: <token>)
  → compact response → return JSON
```

## Key Design Decisions

1. **Token caching with TTL** — avoids auth POST on every tool call. TTL set to 300s (DNAC tokens typically last 1 hour, 5 min margin is safe).

2. **Compact output** — `_compact_device()` extracts only 10 key fields from 50+ field device objects. Reduces token consumption by ~80%.

3. **GET-only surface** — token acquisition (POST) is internal. The LLM only sees GET-semantic tools. Satisfies "only GET methods" constraints.

4. **PYTHONPATH guard** — `sys.path` filtering at module top prevents Hermes venv pollution on Python version mismatches.

5. **SSL disabled by default** — DNAC often uses self-signed certs. `DNAC_VERIFY_SSL=true` enables validation for production.

## DNAC API Quirks & Patterns

### Hostname Filter Requires Exact FQDN

The `hostname` query parameter on `/dna/intent/api/v1/network-device` does **NOT** support partial/substring matching. Passing `hostname=AVSW01` or `hostname=CNCTU18` returns empty results. You must pass the full FQDN: `hostname=CNCTU18-F03-M-C9300-AVSW01.bytedance.net`.

**Workaround**: fetch all devices (`limit=500`) and filter client-side in Python:
```python
devices = get('/dna/intent/api/v1/network-device?limit=500').get('response', [])
matches = [d for d in devices if 'AVSW01' in d.get('hostname', '')]
```

### Event-Series API Returns Bare JSON Array

Unlike most DNAC APIs which wrap results in `{"response": [...]}`, the `/dna/intent/api/v1/event/event-series` endpoint returns a **bare JSON array** directly:
```json
[{"version":"1.0.0","instanceId":"...","name":"AUDIT_LOG",...}, ...]
```
When wrapping this in an MCP tool, handle both shapes or document the difference.

### Config Archive Endpoints Unavailable (404)

These commonly-documented endpoints returned 404 on this DNAC instance (v2.x):
- `/api/v1/network-device/{MAC}/config/archive`
- `/dna/intent/api/v1/network-device/{UUID}/config/archive`

**Fallback for config history**: use the event-series audit log instead (see below).

## Config Change Audit Workflow

To determine who changed a device's configuration and when, use two complementary approaches:

### 1. Running Config Header (per-device)

```python
# GET /dna/intent/api/v1/network-device/{deviceId}/config
config = get(f'/dna/intent/api/v1/network-device/{deviceId}/config')
# Response body IS the raw config text
# Look for header lines:
#   ! Last configuration change at 03:17:58 UTC Mon Jul 6 2026 by sdaadmin
#   ! NVRAM config last updated at 03:17:58 UTC Mon Jul 6 2026 by sdaadmin
```
Note: `response` field contains the raw text config directly. Both timestamps being identical usually means the most recent change was committed to NVRAM (via `write memory`).

### 2. DNAC Audit Log (event-series) — the authoritative record

```python
# Fetch all recent events (paginate with offset)
events = get('/dna/intent/api/v1/event/event-series?limit=500&offset=0')
# Filter for device-specific AUDIT_LOG entries
for e in events:
    if e.get('name') == 'AUDIT_LOG':
        desc = e.get('description', '')
        if '10.75.9.169' in desc or 'AVSW01' in desc:
            ts = datetime.fromtimestamp(e['timestamp']/1000)
            print(f'[{ts}] {desc}')
```

Typical provisioning audit trail for a single config push:
| Time | Event |
|------|-------|
| T+0s | "Received Device Provisioning request for {hostname}" |
| T+1s | "Received request to update port assignment... Added ports [...], deleted ports [...]" |
| T+15s | "Executing command config t\\n..." (actual CLI commands) |
| T+16s | "Updating app consumption: Switch Fabric Provisioning for device {ip}" |
| T+19s | "Service request processing completed successfully." |

### 3. Pagination for Deep History

The event-series endpoint supports `limit` (max 500) and `offset`:
```python
events_p1 = get('/dna/intent/api/v1/event/event-series?limit=500&offset=0')
events_p2 = get('/dna/intent/api/v1/event/event-series?limit=500&offset=500')
events_p3 = get('/dna/intent/api/v1/event/event-series?limit=500&offset=1000')
```
Each page covers roughly 6-12 hours depending on event volume. Three pages (~1500 events) typically covers 24-48 hours.

## Extending the DNAC MCP Server

Suggested additional tools based on operational needs:

| Tool | Endpoint | Purpose |
|------|----------|---------|
| `get_device_config` | `/dna/intent/api/v1/network-device/{id}/config` | Running config with change timestamps |
| `get_audit_logs` | `/dna/intent/api/v1/event/event-series` | Filtered config change history |
| `get_event_detail` | `/dna/intent/api/v1/event/event-series/{instanceId}` | Full event payload |
