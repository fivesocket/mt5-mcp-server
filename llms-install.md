# Connect FiveSocket to Cline

FiveSocket is a hosted MetaTrader 5 MCP server. Use the read-only endpoint for account balances, positions, history, and broker candles. The server runs remotely over Streamable HTTP, so there is no local server to install or API key to configure.

## 1. Add the read-only server

In Cline CLI, run:

```sh
cline mcp add fivesocket https://api.fivesocket.com/mcp/read --transport streamableHttp --yes
```

In the Cline IDE extension, open **MCP Servers → Remote Servers**. Name the server `fivesocket`, enter `https://api.fivesocket.com/mcp/read`, select **Streamable HTTP**, and add it.

## 2. Sign in with OAuth

When Cline opens the authorization page, sign in to FiveSocket or create an account. Allow only `accounts:read` and `data:read`, then return to Cline. If the CLI prompts for authorization separately, run `cline mcp` and choose **Authorize OAuth** for `fivesocket`. Cline manages the OAuth tokens.

## 3. Check the connection on the demo

Open [the FiveSocket demo](https://app.fivesocket.com/demo) and turn it on. The demo needs no broker login. Ask Cline: “Use FiveSocket to list my connected accounts and show the balance of the read-only demo account.” Cline should call `list_connected_accounts`, then `get_account_balance` for account `demo`.

## Trading requires separate approval

The read-only endpoint never exposes trading tools. The full endpoint, `https://api.fivesocket.com/mcp`, is for users who explicitly request a separate connection with the `trading:execute` OAuth permission and enable execution for their own eligible MT5 account. Keep the read-only connection as the default. Ask for explicit approval before configuring execution or taking any trading action.

[FiveSocket MCP documentation](https://docs.fivesocket.com/mcp)
