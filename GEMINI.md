# Spork Extension for Gemini CLI

This extension connects Gemini CLI to Spork's hosted remote MCP server (`https://mcp.spork.run/mcp`), giving you 8 web and media utility tools sharing one credit wallet (`$0.005` per standard call, 1,000 free credits on signup, 0 credits on failures):

- `screenshot_website` — Desktop, mobile, full-page, or CSS selector webpage screenshots with banner/ad blocking
- `url_to_markdown` — JS-rendered webpage and PDF/DOCX/XLSX/CSV extraction to clean Markdown
- `url_to_json` — Schema-validated structured JSON extraction from live webpages
- `html_to_pdf` — Print-ready PDFs from raw HTML or a public URL
- `remove_background` — BiRefNet background removal with optional crop or backdrop replacement
- `image_transform` — Resize, crop, rotate, AVIF/WebP/PNG/JPEG conversion, watermarks, and ESRGAN upscaling
- `transcribe_audio` — Zero-retention Whisper Large v3 Turbo transcription with SRT/VTT/word timestamps
- `generate_image` — FLUX.2 image generation and reference-image editing

## Usage Best Practices

1. Call `get_balance` or `estimate_cost` (both 0 credits) to verify connection readiness or preview batch workloads before spending credits.
2. Chain signed Spork result URLs directly between tools (for example `screenshot_website` -> `image_transform` or `remove_background`) without downloading and re-uploading bytes.
3. Pass `store: false` on supported tools when handling sensitive inputs for zero data retention.
4. Pass `idempotency_key` on paid calls if retrying to guarantee at-most-once billing.
5. Read the `spork://guide` MCP resource (0 credits) if the user asks for SDK, CLI, or webhook integration snippets.

Full documentation: https://spork.run/agents/gemini-cli and https://spork.run/docs/mcp.
