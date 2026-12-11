---
name: wealtharc-overview
description: "Explains what WealthArc data is and which WealthArc MCP tool answers which question about portfolios, positions, transactions, assets, cash accounts, instruments, crypto assets and portfolio daily metrics. Use whenever the user asks about WealthArc, a portfolio, holdings, client assets, AuM, performance or transactions, even if they do not name a tool."
---

# WealthArc overview

WealthArc is a portfolio management system. The WealthArc MCP connector exposes
read-only tools over its data. Every call runs with the permissions of the
signed-in user: the user sees only the portfolios they are allowed to see.

Tool descriptions mention "your API key". That wording comes from the API
documentation. There is no API key in this setup: never ask the user for a key or
token. If a call is rejected with 401 or 403, the user is not signed in or not
authorized; tell them so and stop.

In some clients tool names carry a connector prefix, for example
`wealtharc.GetPortfolios`. This skill uses the bare names.

## Which tool answers which question

| The user asks about | Tool | Notes |
| --- | --- | --- |
| Portfolios, "my portfolios", a portfolio by name | `GetPortfolios` | Start here. Resolve the portfolio id first. |
| One portfolio when the id is known | `GetPortfolioById` | `key` is the id. |
| Holdings, positions, what a portfolio contains | `GetPositions` | Filter by `portfolioId`. Has `statementDate`. |
| One position by id | `GetPositionById` | |
| Transactions, trades, cash movements, history | `GetTransactions` | Filter by `portfolioId` and `transactionDate`. |
| One transaction by id | `GetTransactionById` | |
| Portfolio value, metrics, performance over time | `GetPortfolioDailyMetrics` | One row per portfolio per `statementDate`. |
| One daily metrics row by id | `GetPortfolioDailyMetricsById` | |
| Any asset, "what is asset X" | `GetAssets` / `GetAssetById` | All asset types. |
| Cash accounts | `GetCashAccounts` | Asset subtype. |
| Instruments (securities, funds, bonds) | `GetInstruments` | Asset subtype. |
| Crypto assets | `GetCryptoAssets` | Asset subtype. |

All list tools take the same OData-style parameters. Read
`wealtharc-odata-queries` before writing `select`, `filter`, `orderby`, `top`,
`skip`, `count` or `expand`.

## Working rules

1. Resolve the portfolio first. Call `GetPortfolios` with a `filter` on `name`
   (or list active portfolios with `select: "id,name,currency"`), then use the
   returned `id` in later calls. Never guess an id.
2. Ask which portfolio when the user names none and has more than one.
3. "As of" questions use `GetPortfolioDailyMetrics` for that portfolio, ordered by
   `statementDate desc`, `top: 1`, unless the user gives a date.
4. Always pass `select` with only the fields you need. Results are paged at
   1,000 rows; use `count: true` and `skip` when you need more.
5. Business terms such as AuM, performance or asset categories are defined in
   `glossary.md` next to this file. Apply the definition that is marked confirmed
   and say which one you applied. If a term is missing or marked TODO, say that
   the definition is not confirmed and ask the user how to treat it instead of
   inventing a rule.
6. Present results according to `wealtharc-response-format`. For a portfolio
   overview follow `wealtharc-portfolio-summary`.

## What this connector cannot do

- It does not write, trade, transfer or change anything.
- It does not compute official reports. Numbers you derive from positions or
  metrics are your calculation; say so.
- It does not see data outside the user's permissions.
