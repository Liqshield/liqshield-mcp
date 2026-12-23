# LiqShield MCP — leverage risk for crypto futures

**LiqShield** is a free leverage-risk co-pilot for crypto futures traders. This MCP server lets Claude, ChatGPT, Cursor, VS Code and any
MCP-capable agent answer *"how risky is this leveraged trade?"* with measurements instead of guesses.

- **Remote MCP (streamable HTTP):** `https://liqshield.com/mcp/`
- **REST API:** `https://liqshield.com/v1/`
- **Official MCP Registry:** `com.liqshield/liqshield`
- **Docs:** https://liqshield.com/fp/api-docs · **Website:** https://liqshield.com

## Tools (11, all read-only)

| Tool | What it answers |
|---|---|
| `liq_odds` | Historical odds that price reached your liquidation distance within 1 / 4 / 24 h at a given leverage, with data back to 2023, split by market regime (bull / bear / sideways) |
| `plan_position` | Position size for a chosen risk per trade, liquidation price, loss at the stop, fees |
| `tp_sl_odds` | Target or stop first? Historical race between your take-profit and stop-loss, with costs and break-even win rate |
| `stop_noise` | How far price typically moves against you within N hours, and how often a stop that tight was touched |
| `portfolio_risk` | Stress test of a Hyperliquid account: distance to liquidation per position, effect of a BTC move |
| `funding_summary` / `funding_history` | Current funding and what holding a position for 1 day / 1 week / 30 days has historically cost |
| `recent_liquidations` | Recorded liquidations (longs vs shorts, biggest ones), a lower bound |
| `market_agenda` | Upcoming macro events (FOMC, CPI, jobs…) with how BTC/ETH historically moved in the hour after |
| `risk_appetite` | A transparent market risk-appetite gauge |
| `follow_outcomes` | Do tracked "smart money" wallets actually win after costs? Honest outcome measurement |

## Connect (no key needed)

**Claude.ai / Claude Desktop:** Settings → Connectors → Add custom connector → `https://liqshield.com/mcp/` → sign in or create a free account → Allow. OAuth is detected automatically.

**ChatGPT (Plus/Pro, developer mode):** Settings → Connectors → Advanced → Developer mode (or chatgpt.com/plugins → Add → Create MCP App) → Add custom MCP server → name `LiqShield`, URL `https://liqshield.com/mcp/`, authentication OAuth (auto-detected) → tick "I understand and want to continue" → Create → sign in or create a free account → Allow. Then enable the LiqShield plugin in a chat. Menu names may vary by plan and region.

## Or use a free API key (for scripts)

1. Create a free account: https://liqshield.com/fp/register
2. Create an API key: https://liqshield.com/fp/api-docs
3. Send it as `Authorization: Bearer <key>`

### Claude Desktop / Claude Code

```json
{
  "mcpServers": {
    "liqshield": {
      "type": "http",
      "url": "https://liqshield.com/mcp/",
      "headers": { "Authorization": "Bearer YOUR_LIQSHIELD_KEY" }
    }
  }
}
```

Claude Code: `claude mcp add --transport http liqshield https://liqshield.com/mcp/ --header "Authorization: Bearer YOUR_LIQSHIELD_KEY"`

### Cursor / VS Code

Use the same URL and header in your MCP settings (`.cursor/mcp.json` or VS Code `mcp.json`).

### REST example

```bash
curl -H "Authorization: Bearer $LIQSHIELD_KEY" \
  "https://liqshield.com/v1/liq-odds?coin=BTC&leverage=20&side=long&hours=24"
```

## Example prompts

- "I want to open a 20x ETH long with a 3 % stop. How often has a move like that hit liquidation within 24 hours?"
- "Size a BTC short so I risk at most 1 % of a 2,000 USDT account."
- "What would holding a SOL long for a week have cost in funding historically?"
- "Stress-test my Hyperliquid account 0x… for a 10 % BTC drop."

## Principles

- **Measurements, not signals.** LiqShield never says buy or sell. Historical odds describe the past and do not predict the future.
- **Honest numbers.** Costs included, decision-time data only, coverage and caveats returned with every answer.
- Free tier with fair-use limits. English and Turkish.

Not investment advice. Leveraged trading can lose more than your margin.

Contact: info@liqshield.com
