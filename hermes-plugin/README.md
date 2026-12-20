# Spork for Hermes Agent

More tools than you can shake a fork or spoon at.

Spork connects Hermes Agent to 8 everyday web and media utility tools over one hosted Streamable HTTP MCP server (`https://mcp.spork.run/mcp`) with OAuth 2.1 + PKCE and per-connection spend caps:

- **Website Screenshot** (`screenshot_website`): Desktop/mobile/full-page captures with cookie banner blocking.
- **URL to Markdown** (`url_to_markdown`): Clean Markdown extraction from rendered webpages and documents.
- **URL to JSON** (`url_to_json`): Schema-validated JSON extraction from rendered webpages.
- **HTML to PDF** (`html_to_pdf`): Print-ready PDF rendering from HTML or public URLs.
- **Background Remover** (`remove_background`): Transparent PNG cutouts.
- **Image Transform** (`image_transform`): Resize, crop, format convert (AVIF/WebP/PNG/JPEG), compress, and watermark.
- **Audio Transcription** (`transcribe_audio`): Zero-retention audio transcription.
- **Image Generation** (`generate_image`): Fast and high-detail image generation and editing.
- **Read-only free tools**: `get_balance`, `estimate_cost`, `list_jobs`, and `get_job` spend 0 credits.

## Disclosure & Trust Model

Spork (`https://spork.run`, operated by Family Media LLC) is a paid third-party utility API service:

- Hermes connects to `https://mcp.spork.run/mcp` and sends tool requests to Spork's hosted Cloudflare Workers backend.
- New accounts receive 1,000 free trial credits (no card required); additional credits are pay-as-you-go from $0.005/credit. Tool errors and anti-bot blocks are refunded automatically (0 credits charged).
- Read-only tools (`get_balance`, `estimate_cost`, `list_jobs`, `get_job`) are free (0 credits).
- This plugin marks the `spork` server `trust: untrusted` in `plugin.json` so Hermes prompts for approval before credit-spending tool calls and blocks them in unattended runs unless explicitly permitted.

## Setup

Authenticate with OAuth 2.1 (recommended, supports per-call and daily spend caps):

```bash
hermes mcp add spork --url https://mcp.spork.run/mcp --auth oauth
hermes mcp login spork
```

If you prefer an explicit `trust: untrusted` entry in `~/.hermes/config.yaml`, ensure `trust: untrusted` is preserved on the `spork` MCP server entry.

## Links

- Website: https://spork.run
- Hermes setup guide: https://spork.run/agents/hermes
- Docs: https://spork.run/docs
- Privacy: https://spork.run/legal/privacy
- Terms: https://spork.run/legal/terms
- Support: support@spork.run
