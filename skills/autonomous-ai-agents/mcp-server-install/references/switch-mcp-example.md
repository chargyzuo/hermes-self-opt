# Switch MCP — Network Device Access via NetBox WebSSH

This reference covers the **switch MCP server** pattern: using MCP to execute commands on network switches (Cisco IOS-XE, Huawei S5731, etc.) through the NetBox WebSSH proxy.

## Configuration

The switch MCP is a self-written FastMCP Python script, not a third-party npm/PyPI package.

```yaml
# ~/.hermes/config.yaml
mcp_servers:
  switch:
    command: python3
    args:
      - /Users/bytedance/mcp/switch/switch_mcp_server.py
    enabled: true
    tools: {}
```

**Path**: `/Users/bytedance/mcp/switch/`
- `switch_mcp_server.py` — FastMCP server entry point
- `netbox_client_ro.py` — WebSSH engine via NetBox SSO cookies
- SSO state: `/Users/bytedance/script/NetDevOps_Byte/tasks/sso_state.json`
- Auth refresh: `/Users/bytedance/script/NetDevOps_Byte/tasks/save_auth.py`

## Tool: `switch_execute`

**Parameters:**
- `ip` (str, required) — Switch management IP
- `commands` (list[str], required) — Commands to execute. End with `"quit"` to disconnect.
- `max_wait_time` (int, default 5) — Max seconds per command

**Example:**
```
commands=["screen-length 0 temporary", "dis version", "quit"]
```

**Behavior:**
- Connects via NetBox WebSSH proxy → base64-encodes the IP
- Uses SSO cookie from `sso_state.json`
- If auth fails: auto-runs `save_auth.py` to refresh credentials, then retries once
- Cleans ANSI escape codes from output

## Device Support

| Platform | Verified | Notes |
|----------|----------|-------|
| Cisco IOS-XE (C9200) | ✅ | Works via `/ssh/host/` path |
| Huawei S5731 | ✅ | Works, use Huawei commands (`dis` prefix) |
| Generic | ⚠️ | Any device accessible via NetBox WebSSH proxy |

## Usage Flow

1. User says "登录交换机 <IP>" or "登录 <hostname>"
2. Resolve hostname to IP via NetBox if needed
3. Call `switch_execute(ip=..., commands=[...], max_wait_time=...)`
4. Return cleansed terminal output

## Common Commands

**Cisco:**
```
screen-length 0 temporary
show version
show ip interface brief
show mac address-table
show running-config | section interface
```

**Huawei:**
```
screen-length 0 temporary
dis version
dis ip interface brief
dis mac-address
dis current-configuration
```

## Troubleshooting

**"连接已切断 (触发了设备退出逻辑)"**
- The WebSSH session connected but the device disconnected
- Possible: device not in NetBox, SSH not enabled on device, wrong IP
- Try: verify the IP in NetBox first

**"401 未授权"**
- SSO cookie expired. The MCP auto-refreshes once.
**If persistent: run `python3 /Users/bytedance/script/NetDevOps_Byte/tasks/save_auth.py`

## PYTHONPATH Pollution

Hermes Gateway sets `PYTHONPATH` pointing to its Python 3.11 venv. When `python3` is Python 3.12, this causes `pydantic_core._pydantic_core` import errors. The switch MCP server has **two layers of defense** against this:

### Layer 1: Config-level env isolation

```yaml
# ~/.hermes/config.yaml
mcp_servers:
  switch:
    ...
    env:
      PYTHONPATH: ""    # ← prevents Hermes from passing polluted PYTHONPATH
```

### Layer 2: Self-defense in server code (`switch_mcp_server.py`)

Added at the very top, before importing any third-party packages:

```python
import os
import sys

# Remove Hermes venv paths that PYTHONPATH baked into sys.path
_hermes_venv_prefix = os.path.join(os.path.expanduser("~"), ".hermes")
sys.path = [p for p in sys.path if not p.startswith(_hermes_venv_prefix)]
```

This is necessary because the Python interpreter copies `PYTHONPATH` into `sys.path` before executing any user code — `os.environ.pop()` alone is too late.

### Manual MCP testing (terminal)

```bash
PYTHONPATH="" python3 /Users/bytedance/mcp/switch/switch_mcp_server.py
```

Or via code:

```python
import subprocess, json, time, select
proc = subprocess.Popen(
    ['python3', '/Users/bytedance/mcp/switch/switch_mcp_server.py'],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
    text=True, bufsize=1, env={**dict(__import__("os").environ), "PYTHONPATH": ""}
)

**Manual MCP stdio test (when tools aren't visible in the tool list):**

```python
import subprocess, json, time, select
proc = subprocess.Popen(
    ['python3', '/Users/bytedance/mcp/switch/switch_mcp_server.py'],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
    text=True, bufsize=1, env={**dict(__import__("os").environ), "PYTHONPATH": ""}
)
def sd(d): proc.stdin.write(json.dumps(d) + "\n"); proc.stdin.flush()

sd({"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {
    "protocolVersion": "2024-11-05", "capabilities": {},
    "clientInfo": {"name": "test", "version": "1.0"}}})
time.sleep(0.5)
sd({"jsonrpc": "2.0", "method": "notifications/initialized", "params": {}})
time.sleep(0.3)
sd({"jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": {
    "name": "switch_execute",
    "arguments": {"ip": "10.72.129.8",
        "commands": ["terminal length 0", "show version", "quit"],
        "max_wait_time": 8}}})
time.sleep(6)
ready, _, _ = select.select([proc.stdout], [], [], 5)
if ready: print(proc.stdout.readline().strip())
proc.terminate()
```
