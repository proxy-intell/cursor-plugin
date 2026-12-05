---
name: competitor-sale-calendar
description: "A competitor's sales and promos over the past year, dated, and when the next one likely lands. Use when the user wants a competitor's sale, discount and promo rhythm across the year, and when their next sale is likely to land. Runs on Proxy, the live Meta, Google, LinkedIn and TikTok ad library MCP."
---

# A competitor's sales and promos over the past year, dated, and when the next one likely lands

Runs on [Proxy](https://useproxy.dev/playbooks/competitor-sale-calendar?utm_source=mcp&utm_medium=skill): live Meta, Google, LinkedIn and TikTok (EU) ad libraries over MCP. OAuth, no API keys, free for 20 credits a day.

## Setup

If Proxy's tools (`get_playbook`, `get_meta_ads`) are not available, Proxy is not connected. Tell the user how, then stop:

- Claude Code: `claude mcp add --transport http proxy 'https://mcp.useproxy.dev/mcp?ref=skill-competitor-sale-calendar'`, then `/mcp` to sign in
- Claude, ChatGPT, Cursor and other clients: https://useproxy.dev/welcome?utm_source=mcp&utm_medium=skill

## Run

1. Call `get_playbook` with job `sale_calendar` (free). It returns the current method: exact tool calls, what to look for, and the output format.
2. Follow it step by step. Inputs it needs: 1-3 brands, the market, their domains. Infer missing ones from the conversation or their site and state them.
3. Deliver its output, ready to use, and end with its coverage line.
