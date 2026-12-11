# WealthArc plugin for Claude

Official WealthArc plugin for Claude. It connects Claude to your WealthArc data through the WealthArc MCP server, so you can ask about portfolios, positions, transactions, assets, cash accounts, instruments and portfolio daily metrics in plain language.

The plugin is read-only. Claude sees only the data your WealthArc account is allowed to see.

## What is included

- **WealthArc connector** (`.mcp.json`): the WealthArc MCP server at `https://mcp.wealtharc.com/mcp`.
- **Skills** (`skills/`) that teach Claude how to use the WealthArc tools:

| Skill | What it does |
|---|---|
| `wealtharc-overview` | Explains WealthArc data and which tool answers which question. Includes a glossary of terms. |
| `wealtharc-odata-queries` | How to filter, sort, select and page results of the list tools. |
| `wealtharc-portfolio-summary` | Step-by-step portfolio overview, for example before a client meeting. |
| `wealtharc-response-format` | How to present results: as-of date, currency, number formatting, truncation and errors. |
| `wealtharc-meeting-brief-html` | Turns a meeting brief into a print-ready HTML file with the WealthArc logo, from a self-contained template. |

- **Agents** (`agents/`) for multi-step tasks. Each agent runs the WealthArc tool calls in its own context and returns only the result, so large responses do not fill the conversation:

| Agent | What it does |
|---|---|
| `client-meeting-prep` | One-page brief before a client meeting: key figures and their change over a period, largest holdings, recent activity, open points. Saves it as a branded HTML file. |
| `portfolio-comparison` | Side-by-side comparison of two or more portfolios as of one date: key figures, allocation, largest holdings, activity. |

Agents cannot run commands or access the web. `portfolio-comparison` writes no files; `client-meeting-prep` writes only its HTML brief.

Agents load in Claude Code and Cowork. In Claude chat the skills and the connector work without them.

## Requirements

- A WealthArc account with access to the WealthArc MCP server. Ask your WealthArc administrator or contact WealthArc to enable it.
- Claude (desktop, web or Claude Code).

## Install

1. In Claude, open the directory and add **WealthArc**. The connector and the plugin are added together.
2. Select **Connect** and sign in with your WealthArc account. Claude registers itself with WealthArc automatically: there is no client ID, secret or API key to enter.
3. Ask a question, for example: "Summarize portfolio X as of the latest statement date."

In Claude Code you can install the plugin straight from this repository:

```
/plugin install wealtharc --marketplace WealthArc-Poland/wealtharc-claude-plugin
```

Then run `/mcp`, select the `wealtharc` server and sign in. To add only the connector, without the skills and agents, use its URL:

```sh
claude mcp add --transport http wealtharc https://mcp.wealtharc.com/mcp
```

Then run `/mcp`, select `wealtharc` and sign in.

## Example questions

- "Which portfolios do I have access to?"
- "What does portfolio X hold, grouped by asset class?"
- "Show the last 20 transactions of portfolio X."
- "How has portfolio X performed since the start of the year?"
- "Prepare me for tomorrow's meeting with the client of portfolio X."
- "Compare portfolios X and Y as of the end of last month."

## Data and privacy

- All tools are read-only. The plugin cannot create, change or delete data in WealthArc.
- Every request runs with the permissions of the signed-in user.
- The plugin stores no data. Requests go from Claude directly to the WealthArc MCP server.
- Privacy policy: https://wealtharc.com/privacy-policy
- Terms: https://wealtharc.com/terms

## Support

Contact WealthArc at contact@wealtharc.com.

## License

Apache License 2.0. See [LICENSE](LICENSE).
