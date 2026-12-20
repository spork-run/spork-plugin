---
name: spork
description: "Use Spork's connected MCP tools for website screenshots, webpage and document to Markdown, schema-validated JSON extraction, HTML or URL to PDF rendering, background removal, image transforms, zero-retention audio transcription, and FLUX.2 image generation."
---

# Spork Web and Media Utility Workflows

Use this skill when the user asks to capture a webpage, extract Markdown or structured JSON from a URL or document, render HTML or a webpage to PDF, remove an image background, resize or transform an image, transcribe audio, or generate or edit images through their connected Spork account.

## Workflow Guidelines

1. **Inspect before large batches:** Call `estimate_cost` or `get_balance` to preview workload usage and check active spend caps before running multi-call jobs. Do not run paid tools solely to verify connectivity.
2. **Clean webpage captures:** For `screenshot_website`, prefer `block_banners: true` and `device_scale_factor: 2` for clear presentation screenshots, using `viewport_preset` (`"desktop"`, `"mobile"`, `"og"`) or `full_page: true` as requested.
3. **Webpage audit to PDF pattern:** Combine `screenshot_website` and `url_to_markdown`, synthesize a clean semantic HTML summary, and call `html_to_pdf` to produce a print-ready PDF.
4. **Chain signed result URLs:** Pass signed Spork output URLs directly into `remove_background`, `image_transform`, `html_to_pdf`, or `generate_image` (`reference_image_urls`) so bytes transfer server-side without re-uploading.
5. **Zero Data Retention:** Pass `store: false` on supported tools when handling sensitive inputs so outputs stream directly without disk storage. Audio transcription (`transcribe_audio`) is always zero retention.
6. **Idempotent retries and limits:** Pass an `idempotency_key` (8 to 128 characters) on retryable paid calls. On account limit, cap, or permission refusals, do not retry in a loop; explain the exact limit clearly.
7. **Clear results:** Report the signed result link (noting its 24-hour expiry) and relevant job details.
