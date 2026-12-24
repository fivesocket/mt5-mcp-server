# FiveSocket MT5

FiveSocket is a hosted MetaTrader 5 (MT5) MCP server and REST API. It runs the MT5 terminal on FiveSocket's infrastructure so you can inspect linked MT5 accounts without a Windows PC, a VPS, or an open desktop terminal. MetaTrader 4 is not supported.

## What this power covers

- Live account balance, equity, margin, open positions, and account snapshots
- Paged trade history, paired closed trades, performance summary, and execution audit
- Completed OHLC candles and symbol contract specifications from the account's own broker server
- Prop-firm daily loss and maximum drawdown headroom (`prop_status`) for FTMO, FundedNext, and The5ers programs
- Read-only bar-based strategy backtests (`run_backtest`) on the broker's own candles

## Connection and defaults

- Default server: read-only `https://api.fivesocket.com/mcp/read` via OAuth sign-in.
- Optional trading server: users who want order execution can connect `https://api.fivesocket.com/mcp` explicitly and enable trading per account in FiveSocket with a symbol allowlist and a maximum volume cap.
- If your Kiro MCP client requests default OpenID scopes, set `"oauthScopes": ["accounts:read", "data:read"]` (add `"trading:execute"` only for the full server).
- Never ask the user for an MT5 password, a FiveSocket API key, or payment details in chat. Linking happens in the browser at https://app.fivesocket.com/accounts/link, and a built-in read-only demo is available at https://app.fivesocket.com/demo.

## Where to start

Use the `fivesocket` skill in `skills/fivesocket/SKILL.md` for the full tool list, safety rules, and common prompts. Start every account query with `list_connected_accounts` to get the account id.

FiveSocket is independent and not affiliated with MetaQuotes Ltd. MetaTrader 5 is a trademark of MetaQuotes Ltd.
