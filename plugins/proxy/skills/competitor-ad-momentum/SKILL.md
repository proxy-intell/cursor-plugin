---
name: competitor-ad-momentum
description: "Which competitors are ramping up or pulling back on Meta, the last 30 days against the 30 before. Use when the user wants which competitors are ramping up or pulling back on ads, ad volume this month against last, who is pushing hardest right now. Runs on Proxy, the live Meta, Google, LinkedIn and TikTok ad library MCP."
---

# Which competitors are ramping up or pulling back on Meta, the last 30 days against the 30 before

Runs on [Proxy](https://useproxy.dev/playbooks/competitor-ad-momentum?utm_source=mcp&utm_medium=skill): live Meta, Google, LinkedIn and TikTok (EU) ad libraries over MCP. OAuth, no API keys, free for 20 credits a day.

## Setup

If Proxy's tools (`get_playbook`, `get_meta_ads`) are not available, Proxy is not connected. Tell the user how, then stop:

- Claude Code: `claude mcp add --transport http proxy 'https://mcp.useproxy.dev/mcp?ref=skill-competitor-ad-momentum'`, then `/mcp` to sign in
- Claude, ChatGPT, Cursor and other clients: https://useproxy.dev/welcome?utm_source=mcp&utm_medium=skill

## Run

1. Call `get_playbook` with job `momentum` (free). It returns the current method: exact tool calls, what to look for, and the output format.
2. Follow it step by step. Inputs it needs: 2-10 competitors, the market. Infer missing ones from the conversation or their site and state them.
3. Deliver its output, ready to use, and end with its coverage line.
