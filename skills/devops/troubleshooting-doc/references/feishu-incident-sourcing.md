# Sourcing Troubleshooting Docs from Feishu Incident Chats

Full workflow for turning a Feishu group chat (incident war room) into a structured troubleshooting document with embedded images.

## Trigger

- User provides a Feishu `chat_id` (oc_xxx) and asks for a troubleshooting doc
- User mentions a specific incident and says "从群里写文档"
- User references a known incident group chat

## Workflow

### Step 1: Get Chat Metadata

```bash
lark-cli im chats get --chat-id oc_xxx --as user
```

Extract chat name, which often contains the incident ID (e.g., "伦敦多人连接WiFi后无网络 | IT-44273617").

### Step 2: Pull Message History (Paginated)

```bash
lark-cli im +chat-messages-list --chat-id oc_xxx --as user --page-size 30
```

Check `has_more` in the response. If `true`, use the returned `page_token` for the next page:

```bash
lark-cli im +chat-messages-list --chat-id oc_xxx --as user --page-size 30 --page-token '<token>'
```

**Pitfall:** Page tokens are long (~200 chars). Copy them exactly — no truncation or line breaks. Messages come in reverse chronological order (newest first).

**Stop condition:** Stop when you've reached messages clearly before the incident start, or when `has_more` becomes `false`. For most incidents, 3–5 pages (90–150 messages) cover the full timeline.

### Step 3: Identify and Download Images

Scan message content for image markers:

- **Standalone image messages:** `msg_type: "image"`, content shows `[Image: img_v3_xxx]`
- **Embedded in post messages:** `msg_type: "post"`, content contains `![Image](img_v3_xxx)`

Download each image:

```bash
lark-cli im +messages-resources-download \
  --message-id om_xxx \
  --file-key img_v3_xxx \
  --type image \
  --as user
```

**Pitfall:** `--file-key` and `--type` are REQUIRED. The shortcut won't guess them from `--message-id` alone — you'll get `required flag(s) "file-key", "type" not set`.

**Pitfall:** Some message IDs may return "id not exist" (message deleted after being pulled). Skip these and move on.

### Step 4: Analyze Images

Without a vision tool, use:

```bash
file /path/to/image.jpg
```

This gives dimensions and format. Combine with message context to interpret content:
- High-resolution screenshots (1200×1000+) from infra engineers are usually CLI output (show commands)
- Narrow images (~700×150) are often single-line status bars or error messages
- MAC address tables, port lists often ~1100×550

**For OCR/pixel analysis:** The user may need to view images directly in Obsidian or install an OCR module. Embed images with `![[]]` so they're visible when the note is opened.

### Step 5: Copy to Obsidian Vault

```bash
cp /path/to/img_v3_*.jpg "<vault_path>/Troubleshooting/attachments/"
```

Clean up temp files after:

```bash
rm /path/to/img_v3_*.jpg
```

### Step 6: Build Timeline

Extract key events from messages. Sources of structured data:

1. **Glata incident cards** (`msg_type: "interactive"` from app bots) — contain ticket IDs, timelines, affected scope
2. **System messages** — group joins, meeting starts
3. **Engineer messages with timestamps** — diagnostic findings, actions taken

Organize into chronological table with columns: Time | Event | Source (message #).

### Step 7: Write Document

Follow the `troubleshooting-doc` structure (background → topology → timeline → investigation phases → root cause → solution → verification commands).

Embed images with Obsidian wiki-links:

```markdown
![[attachments/filename.jpg|Description]]
```

Include Glata ticket links and the Feishu chat link.

## Key Participants

Extract from message `sender.name` fields. Group by role (Infra, AV, IT, TS, Management) since incident war rooms typically involve multiple teams.

## Common Pitfalls

- **Time zone confusion:** Feishu message timestamps are UTC+8 (Beijing). London is UTC+1 (summer) = -7 hours. Note this in the doc.
- **Threaded replies:** Messages with `thread_id` and `thread_replies` contain sub-discussions. Check these for important side conversations.
- **System messages clutter:** Skip `msg_type: "system"` messages (join/leave notifications) unless they show when key people were added.
- **Card messages:** `msg_type: "interactive"` cards (Glata updates, notification drafts) contain structured JSON — parse carefully for incident metadata.
