# Noted Deals MCP Server

A free, public, read-only **Model Context Protocol (MCP)** server for [Noted Deals](https://noteddeals.com) — search current US deals, inspect posted price history, and find specification-based buying guides from any MCP-compatible AI assistant.

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Noted%20Deals&connectorUrl=https%3A%2F%2Fnoteddeals.com%2Fmcp)

- **Official MCP Registry:** `com.noteddeals/mcp`
- **Glama Listing & Inspector:** https://glama.ai/mcp/connectors/com.noteddeals/mcp
- **Open Pricing Datasets (CC BY 4.0):** https://noteddeals.com/data
- **Free Shopping Calculators:** https://noteddeals.com/tools
- **Remote Endpoint:** `https://noteddeals.com/mcp`
- **Transport:** Streamable HTTP (stateless JSON-RPC `POST`)
- **Authentication:** None required (no API key, no account)
- **Documentation:** https://noteddeals.com/connector
- **Privacy Policy:** https://noteddeals.com/privacy#connector

## Available Tools

All tools are read-only (`readOnlyHint: true`, `destructiveHint: false`) and return links to Noted Deals pages with timestamped prices. No query text or personal data is logged.

| Tool | Description | Parameters |
|---|---|---|
| `search_deals` | Search live (and optionally ended) US deals posted on Noted Deals. Returns posted price, timestamp, claim steps (coupon/code/drop), and page link. | `query`, `category`, `max_price`, `include_ended`, `limit` (1–10) |
| `price_history` | Look up every price Noted Deals has posted for a specific product (lowest, highest, latest, and live status). Covers our own posted record only. | `product` (product name, ASIN, or URL) |
| `find_guides` | Browse published buying guides, model-vs-model comparisons, and pre-purchase explainers researched from manufacturers' published specs. | `topic`, `limit` |

## Quick Setup

### Claude (Web / Desktop)
1. Open **Settings → Connectors → Add custom connector**
2. **Name:** `Noted Deals`
3. **URL:** `https://noteddeals.com/mcp`
4. Click **Add** (no login needed)

### Claude Code
```bash
claude mcp add --transport http noted-deals https://noteddeals.com/mcp
```

### Cursor / Windsurf / Generic Streamable HTTP Client
```json
{
  "mcpServers": {
    "noted-deals": {
      "url": "https://noteddeals.com/mcp"
    }
  }
}
```

## Example Prompts
- *"Are there any air fryer deals under $150 on Noted Deals?"*
- *"Has Noted Deals posted the AirPods Max 2 before? What's the lowest price it posted?"*
- *"Find buying guides on Noted Deals for tools or USB-C chargers."*

## Data & Disclosure
- Prices reflect the price posted on Noted Deals at the stated timestamp; always verify the current price before buying.
- No ratings, review counts, stock promises, or sponsored placements.
- Noted Deals pages contain clearly disclosed affiliate links.

## Support
Contact `hello@noteddeals.com` or visit [noteddeals.com/connector](https://noteddeals.com/connector).
