# FiveSocket MT5 Agent Plugin

Portable [Agent Plugins v1](https://agent-plugins.org) package for [FiveSocket](https://fivesocket.com) — a hosted MetaTrader 5 (MT5) MCP server that works without a Windows PC, a VPS, or a local MT5 terminal. MetaTrader 4 is not supported.

This directory contains `plugin.json`, `mcp.json`, `skills/fivesocket/SKILL.md`, and `dev.kiro/INSTRUCTIONS.md`. It connects by default to FiveSocket's **read-only** remote MCP server (`https://api.fivesocket.com/mcp/read`) using OAuth 2.1.

## Install

### Hermes Agent

```bash
hermes plugins install fivesocket
hermes plugins enable fivesocket
hermes mcp login fivesocket
```

Or install directly from GitHub:

```bash
hermes plugins install fivesocket/mt5-mcp-server/agent-plugin --no-enable
hermes plugins enable fivesocket
hermes mcp login fivesocket
```

Sign in to FiveSocket in the browser when `hermes mcp login fivesocket` prompts you. If you want to test without a broker login, sign up at [app.fivesocket.com](https://app.fivesocket.com) and turn on the read-only demo at [app.fivesocket.com/demo](https://app.fivesocket.com/demo).

### Kiro Powers

Import this directory from GitHub in Kiro's Powers panel:

```text
https://github.com/fivesocket/mt5-mcp-server/tree/main/agent-plugin
```

If Kiro requests default OpenID scopes instead of FiveSocket's scopes, configure `"oauthScopes": ["accounts:read", "data:read"]` in `~/.kiro/settings/mcp.json` (see `../configs/kiro-read-only.json`).

## Optional trading server

This plugin defaults to the read-only server (`https://api.fivesocket.com/mcp/read`), which exposes account reads, prop-firm loss headroom, trade journal reads, and read-only bar-based backtests, with no order execution tools.

Users who explicitly want trading tools can add `https://api.fivesocket.com/mcp` in their client's MCP configuration and enable trading per account in the FiveSocket dashboard with a symbol allowlist and a per-symbol maximum volume cap.

## Disclosure

- **No local code runs:** this package contains only JSON manifests and Markdown documentation. It ships no Python modules, shell scripts, binaries, background processes, telemetry, or self-updaters.
- **Network calls and auth:** your MCP client connects over HTTPS (Streamable HTTP) to `https://api.fivesocket.com/mcp/read` and authenticates with OAuth 2.1 (S256 PKCE and dynamic client registration). OAuth tokens are stored and refreshed by your client; no broker password or API key is stored in this plugin.
- **Data flow:** tool calls read balance, positions, trade history, candles, symbol specifications, prop-firm status, and backtest results from your linked FiveSocket MT5 account (or the built-in demo). Tool responses are returned to your model provider.
- **Remote tool list:** the tool catalog is served at runtime by `api.fivesocket.com` and is not covered by the pinned git commit SHA.
- **Hermes approval policy:** `plugin.json` marks the `fivesocket` server `trust: untrusted` under `extensions.com.nousresearch.hermes`, so Hermes gates calls according to its untrusted-server policy and fails closed in unattended runs.

## Pricing

Free for 7 days or 100 calls (no card required), then:

- Solo: $9.99/mo (1 MT5 account)
- Multi: $19.99/mo (3 MT5 accounts)
- Multi 5: $29.99/mo (5 MT5 accounts)
- Multi 20: $79.99/mo (20 MT5 accounts)

## Links

- Setup guide: https://fivesocket.com/mcp
- MCP docs: https://docs.fivesocket.com/mcp
- Pricing: https://fivesocket.com/pricing
- Privacy: https://fivesocket.com/privacy
- Terms: https://fivesocket.com/terms
- Support: hello@fivesocket.com

FiveSocket is independent and not affiliated with MetaQuotes Ltd. MetaTrader 5 is a trademark of MetaQuotes Ltd.
