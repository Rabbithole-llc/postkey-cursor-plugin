# Postkey Plugin for Cursor

Run Instagram DM automation, comment-to-DM funnels, follow-to-unlock flows, inbox replies, multi-platform post scheduling, AI video edits, and analytics directly from Cursor through Postkey's hosted MCP server (`https://postkey.pro/mcp`).

Built by [Rabbithole LLC](https://rabbithole.pro) using the official Meta Instagram API.

## What is included

- **Hosted MCP Server (`mcp.json`):** Connects to `https://postkey.pro/mcp` over Streamable HTTP with OAuth 2.1 browser sign-in (no hardcoded API keys).
- **6 Workflow Skills (`skills/`):**
  - `get-started` — Inspect connected accounts, plan limits, and safety settings
  - `comment-to-dm` — Build comment-to-DM, follow-to-unlock, and email-capture flows
  - `inbox-replies` — Triage unread Instagram DMs and queue approval-safe replies
  - `schedule-posts` — Draft and schedule posts across Instagram, Facebook, TikTok, YouTube, LinkedIn, Threads, Pinterest, Bluesky, Telegram, Google Business, and X
  - `edit-video` — Create reels, shorts, captions, and style-cloned edits
  - `results-report` — Summarize post performance, DM conversion rates, and attribution

## Authentication & Safety

1. Install this plugin from Cursor Marketplace (or open the one-click MCP install link below).
2. On first tool call, Cursor opens your browser on Postkey's OAuth consent screen (`https://postkey.pro`).
3. Choose the Postkey profile you want Cursor to access and approve scopes.
4. **Approvals on by default:** Publishing posts, sending DM replies, and enabling live automations wait in **Postkey > Approvals** until a human approves them unless you change that setting per connection.

One-click MCP install link for Cursor:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=postkey&config=eyJ1cmwiOiJodHRwczovL3Bvc3RrZXkucHJvL21jcCJ9
```

## Example Prompts

- *"Set up a comment-to-DM automation on Instagram: when someone comments GUIDE, DM them my guide link after verifying they follow me."*
- *"Show me today's unanswered Instagram DMs and draft concise replies for my approval queue."*
- *"Schedule a 5-day Instagram and LinkedIn post batch from my media library for next week at 9 AM."*
- *"Give me a weekly summary of my top-performing Instagram posts and comment-to-DM conversions."*

## Links

- Website: https://postkey.pro
- MCP Documentation: https://postkey.pro/docs/mcp
- Security: https://postkey.pro/security
- Status: https://status.postkey.pro
- Privacy Policy: https://postkey.pro/privacy
- Terms of Service: https://postkey.pro/terms
- Support: https://postkey.pro/support (`support@postkey.pro`)
