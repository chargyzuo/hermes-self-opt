# Hermes Gateway — Feishu Bot Integration

How to connect a Feishu/Lark app to Hermes Agent's messaging gateway so
the bot responds to @mentions and DMs in Feishu.

## Prerequisites

- A Feishu app with App ID + App Secret (can reuse the one from lark-cli)
- `feishu-platform` plugin enabled in Hermes
- `lark-oapi` Python SDK installed in the Hermes venv

## Setup Steps

### 1. Enable the plugin

```bash
hermes plugins enable feishu-platform
```

### 2. Set credentials in ~/.hermes/.env

```
FEISHU_APP_ID=cli_xxxxxxxxxxxx
FEISHU_APP_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
FEISHU_DOMAIN=feishu
FEISHU_ALLOW_ALL_USERS=true
```

Optional extras: `FEISHU_ALLOWED_USERS`, `FEISHU_HOME_CHANNEL`,
`FEISHU_ENCRYPT_KEY`, `FEISHU_VERIFICATION_TOKEN`.

### 3. Restart the gateway AFTER writing .env

```bash
hermes gateway restart
```

**Critical pitfall:** the gateway reads `.env` at startup. If you write
env vars AFTER the gateway is already running, they won't be picked up.
The restart must come AFTER the `.env` write, not before. Verify with:

```bash
stat -f "env: %Sm" ~/.hermes/.env
grep "Starting Hermes Gateway" ~/.hermes/logs/gateway.log | tail -1
```

The `.env` modification time must be BEFORE the gateway startup time.

### 4. Verify connection

```bash
grep feishu ~/.hermes/logs/gateway.log | tail -5
```

Look for `✓ feishu connected` in the startup log. If absent, the gateway
didn't pick up the creds — check timing and env var spelling.

## Finding Your App Credentials

### Reusing lark-cli's app

If you already ran `lark-cli config init --new`, you have a `cli_`-prefix
app. These apps do NOT appear in the regular "应用列表" on the Feishu Open
Platform. Access it directly:

```
https://open.feishu.cn/app/<app_id>
```

### App Secret location

- **lark-cli** stores the secret in the macOS keychain via go-keyring,
  encrypted. It cannot be extracted programmatically.
- **Get it from the Open Platform:** open the app page above → "凭证与基础信息"
  → copy App Secret.
- If you lost access, create a new "企业自建应用" at https://open.feishu.cn/app.

## Troubleshooting

| Symptom | Likely cause |
|---------|-------------|
| "Gateway running with 1 platform(s)" (no feishu) | `.env` written after gateway started; restart again |
| No feishu lines in gateway log at all | Plugin not enabled or env vars not set |
| `lark_oapi` import error | SDK not installed in hermes venv: `pip install lark-oapi` |
| Bot doesn't respond to @mentions | Check app has bot capability + `im:message` permission in Open Platform |
