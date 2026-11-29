---
name: image-ocr
description: "OCR screenshot images using tesseract CLI — extract text from network device screenshots, terminal output captures, and other images containing text."
version: 1.0.0
platforms: [macos, linux]
metadata:
  hermes:
    tags: [ocr, screenshot, tesseract, image-analysis]
---

# Image OCR via Tesseract CLI

OCR (Optical Character Recognition) for images — extract text from screenshots, terminal captures, diagrams with labels, etc. Uses `tesseract` CLI directly (no Python dependency chain needed).

## When to Use

- Need to read text from a screenshot or image file
- Analyzing network device command output captured as image (e.g., Feishu chat screenshots)
- Extracting error messages, counters, or config from image-based evidence
- Any time you download an image from Feishu/email and need to understand its content

## Prerequisites

```bash
# macOS
brew install tesseract

# Verify
tesseract --version
```

No Python packages required — uses `tesseract` CLI directly.

## Basic Usage

```bash
# OCR an image to stdout (text only, no image metadata)
tesseract image.jpg stdout

# Specify language (default: eng)
tesseract image.jpg stdout -l eng+chi_sim

# For Chinese text screenshots, install Chinese language data:
# brew install tesseract-lang
# tesseract image.jpg stdout -l chi_sim
```

## Batch OCR (all images in directory)

```bash
cd /path/to/images
for f in *.jpg *.png; do
  echo "=== $f ==="
  tesseract "$f" stdout 2>/dev/null
  echo ""
done
```

## OCR Quality Tips

| Image Type | Best Practice |
|------------|---------------|
| Terminal/CLI output | Good results out of box — monospace fonts OCR well |
| Dark background screenshots | May need `-c tessedit_do_invert=1` for light-on-dark text |
| Low resolution | Upscale first: `convert image.jpg -resize 200% large.jpg && tesseract large.jpg stdout` |
| Mixed Chinese/English | Install `tesseract-lang` and use `-l eng+chi_sim` |
| Scanned documents | Use `pymupdf` or `marker-pdf` skill instead (better for PDFs) |

## Common Pitfalls

- **PIL/pytesseract is NOT needed** — `tesseract` CLI works standalone and avoids the broken pip/venv issues common in Hermes
- **The first `tesseract` call includes "Estimating resolution as XXX"** — this is informational, not an error
- **OCR is not perfect** — terminal output lines may have minor character errors (e.g., `G` → `6`, `l` → `1`). For critical numeric values, always note the OCR uncertainty
- **Multi-line tables** — tesseract may merge adjacent columns; use the raw text as a guide, cross-reference with context
- **Deleted images** — Feishu may return HTTP 400 "id not exist" for images that were deleted after your initial message pull. Skip and move on; this is not a credential or scope issue.

## Integration with Feishu Image Downloads

Typical workflow when analyzing Feishu chat screenshots:

```bash
# 1. Pull messages from a chat (may need multiple pages)
lark-cli im +chat-messages-list --chat-id oc_xxx --as user

# 2. Extract image keys from message content
#    - Standalone images: content shows "[Image: img_v3_xxx]"
#    - Post-embedded images: content shows "![Image](img_v3_xxx)"
#    Both use the parent message_id for download

# 3. Download images
lark-cli im +messages-resources-download \
  --message-id om_xxx \
  --file-key img_v3_xxx \
  --type image --as user

# 4. OCR the downloaded image
tesseract img_v3_xxx.jpg stdout

# 5. Cross-reference OCR text with chat context
#    - Network device screenshots → verify command output matches discussion
#    - Terminal captures → cross-check counters/timestamps with timeline
```

**Post-embedded images:** Messages with `msg_type: "post"` may contain inline images using `![Image](img_key)` syntax within the post body. The image is stored as a resource on the **post message itself** — use the post's `message_id` as `--message-id`, not a separate image message.

**Batch download + OCR (all images in a chat):**

```bash
# After pulling messages, extract all image keys and download+OCR
for pair in "om_xxx1 img_v3_aaa" "om_xxx2 img_v3_bbb"; do
  msg=$(echo "$pair" | awk '{print $1}')
  key=$(echo "$pair" | awk '{print $2}')
  lark-cli im +messages-resources-download --message-id "$msg" --file-key "$key" --type image --as user
  tesseract "${key}.jpg" stdout
done
```
