# Spork Plugin for Claude

This Claude plugin pairs Spork's hosted MCP connector (`https://mcp.spork.run/mcp/core`) with a workflow skill (`skills/spork/SKILL.md`) so Claude knows when and how to combine Spork's 7 web and media utility tools:

- Website screenshots (desktop, mobile, full-page, element selector, banner blocking)
- Webpage and document (PDF, DOCX, XLSX, CSV) extraction to Markdown
- Schema-validated structured JSON extraction from live webpages
- Print-ready HTML and URL to PDF rendering
- Image background removal (BiRefNet cutouts)
- Image resizing, cropping, format conversion, compression, and watermarking
- Zero-retention Whisper audio transcription (SRT, VTT, and word timestamps)

All tools share one credit wallet with OAuth 2.1 + PKCE sign-in, per-agent spend caps, zero-credit failure refunds, and optional Zero Data Retention (`store: false`).

## Documentation & Policies

- Documentation: https://spork.run/docs/mcp
- Claude Setup Guide: https://spork.run/agents/claude
- Support: https://spork.run/contact
- Privacy Policy: https://spork.run/legal/privacy
- Terms of Service: https://spork.run/legal/terms
