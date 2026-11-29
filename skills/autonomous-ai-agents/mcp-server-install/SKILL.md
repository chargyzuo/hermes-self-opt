---
name: mcp-server-install
description: "Install, configure, and troubleshoot third-party MCP servers in Hermes Agent — npm/Bun packages and PyPI modules that provide external tool capabilities (messaging, databases, APIs)."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [macos, linux]
metadata:
  hermes:
    tags: [mcp, servers, configuration, hermes, setup, integration]
    related_skills: [hermes-agent]
---

# MCP Server Installation (Third-Party Packages)

This skill covers installing MCP servers published on npm or PyPI into Hermes Agent. These are pre-built servers that bridge messaging platforms, databases, APIs, and web services — as opposed to self-written FastMCP Python scripts.

## Before You Start: MCP vs Built-in Gateway

Some messaging platforms (WeChat, Feishu, etc.) can be connected to Hermes
through **two different mechanisms**. Always check which applies:

| Mechanism | What it provides | When to use |
|-----------|-----------------|-------------|
| **MCP Server** (this skill) | Tools you call manually in-session | Occasional send/read operations |
| **Built-in Gateway** (`hermes gateway setup`) | Full-time chatbot, auto-reply | Always-on messaging |

For **WeChat**, both paths are documented together in
[`references/wechat-mcp-example.md`](references/wechat-mcp-example.md).
If the user asks about messaging platforms, load that reference and use the
**Decision Guide** section to help them choose.

## Decision: npm vs PyPI

| Package format | How to run | Look for |
|----------------|------------|----------|
| **npm / Bun** | `bunx <package>` or `npx <package>` | TypeScript/Node.js repos, `package.json` |
| **Python (pip)** | `python3 -m <module>` | Python repos, `pyproject.toml`, `requirements.txt` |

If a repo has both, prefer Bun/npm for simpler lifecycle (auto-cache, no venv management).

## Workflow

### 1. Discover MCP Servers

Search GitHub for `<keyword> mcp server`. Key quality signals:
- Stars > 30
- Clear README with tool list and config examples
- MIT or Apache license
- Recent commits (< 12 months)

### 2. Check Runtime Requirements

```bash
which bun      # Bun runtime (brew install oven-sh/bun/bun if missing)
which npx      # For npm packages without bun
python3 --version  # For Python packages
```

### 3. Add to Hermes Config

**For Bun/npm packages:**
```yaml
mcp_servers:
  <server-name>:
    command: bunx       # or npx
    args:
      - <npm-package-name>
    enabled: true
```

**For Python packages (pip-installed):**
```yaml
mcp_servers:
  <server-name>:
    command: python3
    args:
      - -m
      - <module_name>
    enabled: true
```

### 4. Test Connection

```bash
hermes mcp test <server-name>
```

Expected success:
```
✓ Connected (Xms)
✓ Tools discovered: N
  <tool1>     <description>
```

### 5. (If Needed) Authenticate

Some MCP servers expose login tools (e.g. `login_qrcode`, `check_qrcode_status`). Use them in-session to authenticate.

**QR code lifecycle**: QR codes expire after ~2-3 minutes. If the user says "expired", call `login_qrcode` again to generate a fresh one. Display the terminal QR with `cat ~/.../qrcode.txt` so the user can scan immediately.

### 6. Verify Tools Are Available

After config + auth, start a **new session** (`/new` in CLI, or exit and re-run `hermes`). MCP tools are only discovered at process startup — `hermes mcp test <name>` confirms the connection, but the tools don't appear in the current session's tool registry until restart.

```bash
# Test connection (works in any session)
hermes mcp test <server-name>

# Verify tools are callable — try the simplest tool
# e.g. for wechat: mcp_wechat_check_qrcode_status
```

### 7. (If Tools Don't Inject) MCP Native Client Troubleshooting

If `hermes mcp test <name>` shows `✓ Connected` but the MCP tools never appear in the agent's tool list (e.g. `switch_execute`, `mcp_switch_switch_execute` not callable), the issue is the native MCP client — not the MCP server.

#### Check the mcp SDK

```bash
# Verify the mcp Python package is functional
/Users/bytedance/.hermes/hermes-agent/venv/bin/python3 -c "import mcp"
```

If this fails with `ModuleNotFoundError` or `ImportError` (e.g. `pydantic_core._pydantic_core`), the SDK is broken and the native MCP client silently skips tool injection.

#### Fix the mcp SDK

The Hermes venv often ships without a `pip` binary. Recover it first:

```bash
# 1. Install pip into the venv
/Users/bytedance/.hermes/hermes-agent/venv/bin/python3 -m ensurepip --upgrade

# 2. Upgrade the mcp SDK
/Users/bytedance/.hermes/hermes-agent/venv/bin/python3 -m pip install --upgrade mcp
```

#### mcp_discovery_timeout Too Short (Common Root Cause)

If a Python-based MCP server (or any server with expensive startup imports) shows `✓ Connected` in `hermes mcp test` but tools never appear:

```bash
# Check the current timeout
grep mcp_discovery_timeout ~/.hermes/config.yaml

# Default is 1.5s — too short for servers that take 3-6s to init
hermes config set mcp_discovery_timeout 10
```

The `mcp_discovery_timeout` controls how long Hermes waits for MCP tools to be discovered **at startup**. If the server's `import` + startup time exceeds this value, tools are silently skipped. The fix is permanent but requires a Hermes restart to take effect.

**How to diagnose**: Run `hermes mcp test <name>` — if the reported connection time (e.g. `✓ Connected (5071ms)`) exceeds the configured timeout, this is the root cause.

#### Tools Still Not Available After Fix

- **`/reload-mcp` in v0.17.0** — This slash command restarts the MCP subprocesses but does NOT re-inject tools into the running agent session. The native MCP client (docs: "no hot-reload currently") discovers tools only at process startup.
- **Solution**: Type `/reset` or start a new `hermes` session. MCP tools will appear upon session restart.

#### Verify Native MCP is Active

When working correctly, MCP tools are registered with the naming pattern:
```
mcp_{server_name}_{tool_name}
```
Example: server `switch`, tool `switch_execute` → `mcp_switch_switch_execute`

These appear alongside built-in tools like `terminal`, `read_file`, etc.

### 8. User Preference: MCP Tools Over Scripting

When an MCP server is configured and the tools are available, **always prefer using the MCP tool directly** over writing inline Python scripts that call the underlying library. The user's established convention is:

> 「登录交换机」= 使用 switch MCP 通过 Netbox WebSSH 代理登录

The MCP tool provides proper error handling (SSO credential refresh, retry logic) that inline scripts bypass.

## 🚨 Critical Pitfalls

### 1. `args` Must Be YAML List, NOT String

This is the #1 mistake. `hermes config set mcp_servers.<name>.args '["..."]'` stores the value as a YAML **string**. The MCP client requires a list.

```yaml
# ✓ Correct
mcp_servers:
  wechat:
    args:
      - mcp-wechat-server

# ✗ Wrong — hermes mcp test fails with:
# "Input should be a valid list"
mcp_servers:
  wechat:
    args: '["mcp-wechat-server"]'
```

**Fix**: Edit `~/.hermes/config.yaml` directly. Change the `args:` line from string to YAML list format.

### 2. macOS Incompatibility: pywin32

`mcp_server_wechat` (PyPI) depends on `pywin32` — a Windows-only library. On macOS, `pip install` fails with:
```
ERROR: Cannot install ... because these package versions have conflicting dependencies.
The conflict is caused by: pywechat127 ... depends on pywin32>=308
```

**Workaround**: Use the Bun/npm-based alternative (e.g. `mcp-wechat-server`) instead.

### 3. `bunx` Auto-Installs

No manual `npm install` needed. `bunx <pkg>` automatically downloads from npm and caches it.

### 4. Authentication Persists

MCP servers that use file-based login state (e.g. `~/.mcp-wechat-server/account.json`) keep credentials across Hermes sessions. No re-login needed after initial scan.

### 5. Runtime Environment

MCP servers run as subprocesses of Hermes. They see the same environment (PATH, home directory) as the Hermes process. For Python packages, dependencies must be installed in the system Python or an active venv.

### 6. PYTHONPATH Pollution (Native Python MCP Servers)

Hermes Gateway sets `PYTHONPATH` to include its own venv (`~/.hermes/hermes-agent/venv/lib/python3.11/site-packages`). If the system `python3` is **Python 3.12**, this causes runtime errors like:

```
ModuleNotFoundError: No module named 'pydantic_core._pydantic_core'
```

Because the venv's `pydantic_core` is compiled for Python 3.11 and can't be loaded by 3.12.

**When it bites you:**
- Manually starting an MCP server process in the terminal (`python3 mcp_server.py`) fails
- `from mcp.server.fastmcp import FastMCP` triggers the import error
- The server never starts, and the MCP client connection hangs/breaks

**Why `os.environ.pop(...)` alone doesn't work:**
The Python interpreter reads `PYTHONPATH` at startup and *bakes its contents into `sys.path`* before executing any user code. By the time your script calls `os.environ.pop("PYTHONPATH", None)`, the offending paths are already in `sys.path`. You must also clean `sys.path`.

#### Fix A: Env isolation in Hermes config (recommended)

Prevents Hermes from passing the polluted PYTHONPATH to the MCP server's subprocess:

```bash
hermes config set mcp_servers.<name>.env.PYTHONPATH ""
```

Result in `~/.hermes/config.yaml`:
```yaml
mcp_servers:
  <name>:
    command: python3
    args:
      - /path/to/server.py
    enabled: true
    env:
      PYTHONPATH: ""
```

#### Fix B: Self-defense in the MCP server code

Add this at the top of `mcp_server.py`, **before** importing any third-party packages. This removes Hermes venv paths that PYTHONPATH already injected into `sys.path`:

```python
import os
import sys

# Remove Hermes venv paths that PYTHONPATH baked into sys.path
_hermes_prefix = os.path.join(os.path.expanduser("~"), ".hermes")
sys.path = [p for p in sys.path if not p.startswith(_hermes_prefix)]
```

#### Fix C: Manual terminal testing

Clear PYTHONPATH per-invocation:
```bash
PYTHONPATH="" python3 /path/to/mcp_server.py
```

Or when testing via stdio JSON-RPC from within a Hermes session:
```python
import subprocess, json
proc = subprocess.Popen(
    ['python3', '/path/to/server.py'],
    env={**dict(__import__('os').environ), 'PYTHONPATH': ''},
    stdin=subprocess.PIPE, stdout=subprocess.PIPE, ...
)
```

**Note:** The MCP server that Hermes spawns at startup may or may not be affected depending on how Hermes manages its subprocess environment (the Gateway's `_resolve_venv_env` function actively sets PYTHONPATH, but the MCP subprocess spawn code may filter it). Fixes A + B together provide complete immunity regardless of how the server is launched.
