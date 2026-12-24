# FiveSocket MT5

This extension connects Gemini CLI to the hosted FiveSocket MetaTrader 5 (MT5) MCP server in read-only mode (`https://api.fivesocket.com/mcp/read`). No Windows PC, VPS, or local MT5 terminal is required. MetaTrader 4 is not supported.

## Sign-in and account setup

- Run `/mcp auth fivesocket` in Gemini CLI to sign in with OAuth.
- To try FiveSocket without a broker login, sign up at https://app.fivesocket.com and enable the built-in read-only demo at https://app.fivesocket.com/demo.
- To link a live or demo MT5 account, open https://app.fivesocket.com/accounts/link in a browser. Never ask for an MT5 password, a FiveSocket API key, or payment details in chat.
- If `list_connected_accounts` returns no accounts or a tool says setup is incomplete, pass on the link returned by the tool.

## Default read-only access and optional trading

- By default, this extension uses `https://api.fivesocket.com/mcp/read` (balances, equity, positions, trade history, broker candles, symbol specs, prop-firm loss headroom, and read-only bar-based backtests). No trading tools are exposed.
- To opt into trading tools, override the `fivesocket` server in `~/.gemini/settings.json` with `"httpUrl": "https://api.fivesocket.com/mcp"` and enable execution per account in the FiveSocket dashboard with a symbol allowlist and maximum volume cap. Always confirm account, symbol, side, volume, and prices with the user before submitting or changing an order.

FiveSocket is independent and not affiliated with MetaQuotes Ltd. MetaTrader 5 is a trademark of MetaQuotes Ltd.
