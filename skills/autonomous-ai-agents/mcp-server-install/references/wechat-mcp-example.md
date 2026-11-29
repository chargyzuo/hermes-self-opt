# WeChat × Hermes: Two Approaches

Hermes can bridge WeChat through two completely different mechanisms. Which you
choose depends on whether you want a **full-time chatbot** (gateway) or
**on-demand message tools** (MCP server).

---

## Approach 1: Gateway Weixin Platform (Built-in)

A **first-class Hermes messaging platform** — the gateway long-polls Tencent
iLink Bot API for incoming messages and dispatches them to the agent, just like
Telegram or Discord. Best for "someone sends my bot a message → Hermes replies
automatically" scenarios.

### Architecture

```
WeChat user → iLink API → Hermes Gateway → Agent → reply → iLink → WeChat user
```

### Requirements

- `aiohttp` and `cryptography` Python packages (install: `pip install aiohttp cryptography`)
- A WeChat mobile app to scan the QR code

### Setup Procedure

Run the interactive wizard:

```bash
hermes gateway setup
```

Select `Weixin / WeChat` from the platform list. The wizard will:

1. Check dependencies (aiohttp + cryptography)
2. Call Tencent iLink's `get_bot_qrcode` endpoint to get a QR code
3. Render the QR as ASCII in the terminal
4. Poll for scan status every second (up to 8 minutes)
5. Auto-refresh expired QR codes (up to 3 retries)
6. On confirmed → fetch `ilink_bot_id` + `bot_token` + `base_url`
7. Save credentials to `~/.hermes/.env`

### Environment Variables (Set by `hermes gateway setup`)

| Variable | Description | Default |
|----------|-------------|---------|
| `WEIXIN_ACCOUNT_ID` | Bot identifier from iLink | (required) |
| `WEIXIN_TOKEN` | Bot authentication token | (required) |
| `WEIXIN_BASE_URL` | iLink API base | `https://ilinkai.weixin.qq.com` |
| `WEIXIN_CDN_BASE_URL` | Media CDN base | `https://novac2c.cdn.weixin.qq.com/c2c` |
| `WEIXIN_DM_POLICY` | DM access control | `pairing` |
| `WEIXIN_GROUP_POLICY` | Group chat policy | `disabled` |
| `WEIXIN_ALLOWED_USERS` | DM allowlist (comma-separated) | (none) |
| `WEIXIN_GROUP_ALLOWED_USERS` | Group allowlist | (none) |
| `WEIXIN_HOME_CHANNEL` | Home chat for cron delivery | (none) |
| `WEIXIN_SPLIT_MULTILINE_MESSAGES` | Split long messages | `false` |

### DM Policy Options

Set during `hermes gateway setup`:

| Policy | Behavior |
|--------|----------|
| `pairing` (default) | Unknown users send a request; you approve via `hermes pairing approve` |
| `open` | Any user can DM the bot |
| `allowlist` | Only users in `WEIXIN_ALLOWED_USERS` |
| `disabled` | No DMs accepted |

### Important: Bot Identity vs Personal Account

QR login connects an **iLink bot identity** (e.g. `xxx@im.bot`), **not** a
scriptable personal WeChat account. This means:

- Users see replies from the bot identity, not your personal account
- **Ordinary WeChat groups typically cannot invite an `@im.bot` account**
- iLink does not deliver ordinary-group events for most bot account types
- Group chat support depends entirely on what iLink allows for your account tier

### Running the Gateway

```bash
# Foreground (testing)
hermes gateway run

# Background service
hermes gateway install
hermes gateway start

# Status
hermes gateway status

# Logs
tail -f ~/.hermes/logs/gateway.log | grep weixin
```

### How It Works (Technical)

- **Long-poll**: adapter calls `ilink/bot/getupdates` every ~35s to pull new messages
- **Context tokens**: every outbound reply echoes the latest `context_token` for the peer (iLink requirement)
- **Media**: AES-128-ECB encrypted CDN transfer for images, video, voice, and files
- **Debounce**: text messages are batched (3s delay, 5s split delay) to handle burst delivery cleanly
- **Rate limit**: circuit breaker after N rate-limit errors within a window
- **Dedup**: 5-minute TTL dedup for iLink's occasional duplicate delivery
- **Message editing**: NOT supported (WeChat does not support editing sent messages)

### Verification

After the gateway is running, send a message to the bot from another WeChat
account. Hermes should reply within seconds. Check:

```bash
grep -i "weixin" ~/.hermes/logs/gateway.log | tail -10
```

---

## Approach 2: MCP WeChat Server (Community)

A **tool-based approach** using `mcp-wechat-server` — an npm package that
exposes WeChat operations as Hermes tools. Best for "I occasionally want to
send/read WeChat messages from within a Hermes session".

### Comparison

| Dimension | Gateway (Built-in) | MCP Server (Community) |
|-----------|-------------------|----------------------|
| Message delivery | Automatic long-poll | Manual polling via tool |
| Auto-reply | Yes | No (you must call tools) |
| Works while Hermes is idle | Yes (gateway runs) | No (only in-session) |
| Identity | iLink bot (@im.bot) | Likely same protocol | 
| Setup complexity | Wizard (`hermes gateway setup`) | Add YAML + login |
| Always-on | Yes (needs gateway service) | No |

### Config Entry

```yaml
mcp_servers:
  wechat:
    command: bunx
    args:
      - mcp-wechat-server
    enabled: true
```

### Setup

1. Install Bun: `brew install oven-sh/bun/bun`
2. Add config YAML to `~/.hermes/config.yaml` under `mcp_servers:`
3. Test: `hermes mcp test wechat`
4. In-session: call `mcp_wechat_login_qrcode` → display QR → scan with phone
5. Use `mcp_wechat_get_messages` / `mcp_wechat_send_text_message` manually

### Tools Provided

| Tool | Description |
|------|-------------|
| `mcp_wechat_login_qrcode` | Generate WeChat login QR code |
| `mcp_wechat_check_qrcode_status` | Check if QR was scanned/confirmed |
| `mcp_wechat_logout` | Log out and clear credentials |
| `mcp_wechat_get_messages` | Poll for new messages |
| `mcp_wechat_send_text_message` | Send a text message to a WeChat user |
| `mcp_wechat_send_typing` | Show/cancel "typing..." indicator |

### Data Storage

All state lives in `~/.mcp-wechat-server/`:
- `account.json` — Bot token and user ID (permissions 600)
- `state.json` — Message cursor
- `qrcode.txt` / `qrcode.png` — QR codes
- Credentials persist across Hermes sessions

---

## Decision Guide

```
Do I want a full-time WeChat chatbot?
├─ YES → Gateway Weixin Platform (Approach 1)
│         └─ `hermes gateway setup` → `hermes gateway run`
│
└─ NO  → Do I want to send/read WeChat messages occasionally?
         ├─ YES → MCP WeChat Server (Approach 2)
         │         └─ Add config → login via tool → use tools
         │
         └─ NO  → Neither approach is what you need
```

---

## References

- Hermes source: `gateway/platforms/weixin.py` — Weixin adapter (2379 lines)
- Hermes source: `hermes_cli/gateway.py` lines ~5434-5594 — `_setup_weixin()` wizard
- MCP server: [`mcp-wechat-server`](https://github.com/Howardzhangdqs/mcp-wechat-server) on npm
- iLink API: `https://ilinkai.weixin.qq.com`
