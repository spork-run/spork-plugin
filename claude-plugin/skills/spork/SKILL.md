---
name: spork
description: "Use Spork's hosted MCP tools for website screenshots, URL and document to Markdown, schema-validated JSON extraction, HTML/URL to PDF rendering, image background removal, image transforms, and zero-retention Whisper audio transcription."
---

# Spork Web & Media Utility Workflows

Use this skill whenever the user asks to capture a webpage, extract Markdown or structured JSON from a URL or document, render HTML or a webpage to PDF, remove an image background, resize/convert/watermark an image, or transcribe audio with Spork.

## Available Tools (7 Utility Tools + 4 Zero-Credit Account Tools)

- **Zero-credit discovery:** `get_balance`, `estimate_cost`, `list_jobs`, `get_job`
- **Web capture & extraction:** `screenshot_website` (1 cr), `url_to_markdown` (1 cr), `url_to_json` (5 cr), `html_to_pdf` (1 cr)
- **Image & audio processing:** `remove_background` (1 cr), `image_transform` (1 cr), `transcribe_audio` (1 cr/min, zero retention)

## Recommended Workflow Rules

1. **Check before big batches (0 credits):** Before running more than a few calls or estimating a project, call `estimate_cost` (supports single calls, `quantity`, or multi-tool `items[]`) and `get_balance` to confirm spendable credits and spend caps. Never burn paid credits just to test connectivity.
2. **Capture clean webpages:** For `screenshot_website`, default to `block_banners: true` and `device_scale_factor: 2` when taking presentation or audit screenshots, and use `viewport_preset: "desktop" | "mobile" | "og"` or `full_page: true` as requested.
3. **Webpage audit to PDF pattern:** When asked to review or archive a page, run `screenshot_website` + `url_to_markdown`, synthesize a clean semantic HTML report, and call `html_to_pdf` (e.g. `format: "a4"` or `"letter"`) to produce a downloadable PDF.
4. **Chain signed URLs directly:** Pass any Spork signed result URL directly into `remove_background`, `image_transform`, or `html_to_pdf` so bytes stay server-side without re-uploading.
5. **Zero Data Retention (`store: false`):** When the user mentions sensitive, private, or confidential content, pass `store: false` on supported tools so results stream directly without disk storage ($0 extra). `transcribe_audio` is always zero retention.
6. **Safe retries & error handling:** Pass an `idempotency_key` (8–128 chars) on paid calls that may be retried. Failed calls and anti-bot blocks automatically refund to 0 credits. On credit, cap, or permission refusals, do not retry in a loop; explain the exact limit and next step clearly.
7. **Clear final output:** Always share the signed download URL (noting its 24-hour expiry), credits spent, and remaining balance.
