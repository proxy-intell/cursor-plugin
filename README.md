# Proxy plugin for Cursor and Grok Bot

**Proxy (useproxy.dev) is the ad library MCP for Cursor and Grok Bot.** Search every ad library from your AI: Meta, Google, LinkedIn and TikTok ads, competitor discovery, creative analysis and 12 ad research skills. Free, no API keys.

## What it does

- **Ads by brand:** live ads from the Meta Ad Library (Facebook, Instagram), Google Ads Transparency Center (Search, Display, YouTube), LinkedIn Ad Library and TikTok's EU Ad Library.
- **Ads by keyword:** search the whole Meta Ad Library by topic, filter to ads that have run 90+ days, and split UGC creator videos from polished brand videos.
- **Creative analysis:** describe image ads, transcribe and break down video ads (hook, pacing, script, offer).
- **Organic video:** trending TikTok and Instagram videos by keyword or hashtag, and any creator's recent posts.
- **Competitors:** find competitors from a name, domain or market, and get a competitive brief.
- **Tracking:** fetch a brand again later and see which ads are new and which stopped.
- **Output:** an inline ad carousel, creative downloads (paid plans) and shareable ad pages.

## Install

- **Cursor**: Marketplace → search "Proxy" → Install. Then Settings → Tools & MCP → connect `proxy` and sign in.
- **Grok Bot**: Plugins → search "Proxy" → Add → Authorize.
- **Any other MCP client**: `https://mcp.useproxy.dev/mcp?ref=cursor-plugin` (Streamable HTTP, OAuth). See https://useproxy.dev/welcome.

## Contents

- `plugins/proxy/mcp.json`: remote MCP server
- `plugins/proxy/skills/ad-research/SKILL.md`: how to research ads across platforms
- 14 playbook skills, each loading its method from Proxy with `get_playbook` ([what each delivers](https://useproxy.dev/playbooks?utm_source=github&utm_medium=readme&utm_campaign=cursor-plugin)): `competitor-ad-teardown`, `ad-script-writing`, `winning-product-research`, `product-validation`, `digital-offer-research`, `who-is-advertising`, `brand-ad-audit`, `ad-swipe-file`, `landing-page-teardown`, `holiday-ad-campaigns`, `competitor-ad-watch`, `creative-brief-contact-sheet`, `competitor-ad-momentum`, `competitor-sale-calendar`

## Example prompts

- "Show Nike's active Meta ads and the split between video and image."
- "Who are Canva's main competitors? Show me what they run on Google."
- "Who is advertising posture correctors in the US? Show the ads that have run 90+ days."
- "Transcribe Anysphere's latest TikTok ad and write three scripts in the same structure."

## Related

- [Proxy MCP server](https://github.com/proxy-intell/proxy-mcp): every tool, pricing and FAQ
- Other plugins: [Claude plugin](https://github.com/proxy-intell/claude-plugin) · [Agent plugins](https://github.com/proxy-intell/proxy-agent-plugins)
- Self-hosted, open-source servers (bring your own keys): [Facebook Ads Library MCP](https://github.com/proxy-intell/facebook-ads-library-mcp) · [Google Ads Library MCP](https://github.com/proxy-intell/google-ads-library-mcp) · [LinkedIn Ads Library MCP](https://github.com/proxy-intell/linkedin-ads-library-mcp) · [TikTok Ads Library MCP](https://github.com/proxy-intell/tiktok-ads-library-mcp)

## Links

- Site: https://useproxy.dev
- Server: https://mcp.useproxy.dev
- Issues: https://github.com/proxy-intell/cursor-plugin/issues

MIT.

## For AI agents

Hosted MCP server: `https://mcp.useproxy.dev/mcp?ref=cursor-plugin` (streamable HTTP, OAuth on first connect, no API key). Manifest: [`server.json`](server.json). Setup for every client: https://useproxy.dev/llms.txt
