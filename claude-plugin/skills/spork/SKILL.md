---
name: spork
description: "Use Spork's hosted tools for public website screenshots, URL and document to Markdown, schema-validated JSON extraction, HTML or public URL to PDF rendering, image background removal, image transforms, and zero-retention audio transcription."
---

# Spork Web and Media Utility Workflows

Use this skill whenever the user asks to capture a public webpage, extract Markdown or structured JSON from a public URL or document, render HTML or a public webpage to PDF, remove an image background, resize or convert an image, or transcribe audio with Spork.

## Available Tools

- **Zero-credit discovery:** `get_balance`, `estimate_cost`, `list_jobs`, `get_job`
- **Web capture and extraction:** `screenshot_website` (1 credit), `url_to_markdown` (1 credit), `url_to_json` (5 credits), `html_to_pdf` (1 credit)
- **Image and audio processing:** `remove_background` (1 credit), `image_transform` (1 credit), `transcribe_audio` (1 credit per minute, zero retention)

## Workflow Guidelines

1. **Estimate before batches (0 credits):** Before running multiple paid calls, call `estimate_cost` and `get_balance` to preview credit cost and confirm remaining credits and spend caps. Never spend credits solely to check connectivity.
2. **Clean webpage captures:** For `screenshot_website`, prefer `block_banners: true` and `device_scale_factor: 2` for crisp screenshots, and choose `viewport_preset: "desktop"`, `"mobile"`, `"og"`, or `full_page: true` as requested.
3. **Webpage review to PDF pattern:** When asked to review or archive a public page, call `screenshot_website` and `url_to_markdown`, write a clean semantic HTML report, and call `html_to_pdf` to produce a print-ready PDF.
4. **Chain result links directly:** Pass any signed Spork result link directly into `remove_background`, `image_transform`, or `html_to_pdf` so media transfers server-side without re-uploading.
5. **Zero Data Retention:** When handling private or sensitive content, pass `store: false` on supported tools so outputs stream directly without disk storage at no extra cost. Audio transcription is always zero retention.
6. **Idempotent retries and limits:** Pass an `idempotency_key` (8 to 128 characters) on paid calls that may be retried. Tool failures and anti-bot blocks refund automatically to 0 credits. On credit, cap, or permission refusals, do not retry in a loop; explain the exact limit clearly.
7. **Clear summaries:** Share the signed result link (noting its 24-hour expiry), credits spent, and remaining balance.
