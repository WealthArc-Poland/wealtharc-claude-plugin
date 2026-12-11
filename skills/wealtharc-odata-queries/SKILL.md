---
name: wealtharc-odata-queries
description: "How to fill the select, expand, filter, orderby, top, skip and count parameters of the WealthArc MCP list tools (GetPortfolios, GetPositions, GetTransactions, GetAssets, GetCashAccounts, GetInstruments, GetCryptoAssets, GetPortfolioDailyMetrics) and the key parameter of the ById tools. Use whenever you call a WealthArc tool, even if the user does not mention filtering or sorting."
---

# Querying WealthArc MCP tools

The list tools accept OData-style parameters. The by-id tools
(`GetPortfolioById`, `GetPositionById`, `GetTransactionById`, `GetAssetById`,
`GetPortfolioDailyMetricsById`) take `key` plus optional `select` and `expand`.

## Parameters

| Parameter | Type | Use |
| --- | --- | --- |
| `select` | string | Comma-separated field names. Always set it. Example: `"id,name,currency"`. |
| `filter` | string | OData boolean expression. Example: `"portfolioId eq 32675"`. |
| `orderby` | string | Field and direction. Example: `"statementDate desc"`. |
| `top` | integer | Page size, at most 1000. Use 100 unless you need more. |
| `skip` | integer | Rows to skip for the next page. |
| `count` | boolean | `true` returns the total row count with the page. |
| `expand` | string | Nested collections to include. Only when you need them. |
| `key` | integer | The record id, for the by-id tools. |

Use the parameter names exactly as listed above, without the dollar sign that
OData URLs put in front of them. The tool descriptions show URL examples with
that dollar sign; translate them into parameters.

## Filter syntax

- Comparison: `eq`, `ne`, `gt`, `ge`, `lt`, `le`. Combine with `and`, `or`.
- Strings in single quotes: `currency eq 'CHF'`, `name eq 'Smith Family'`.
- Numbers and booleans bare: `portfolioId eq 32675`, `isActive eq true`.
- Dates bare in ISO form: `statementDate ge 2026-10-01`,
  `transactionDate ge 2026-01-01 and transactionDate lt 2026-02-01`.

## Fields known from the tool contract

| Tool | Fields seen in examples |
| --- | --- |
| `GetPortfolios` | `id`, `name`, `currency`, `isActive` |
| `GetPositions` | `id`, `portfolioId`, `assetId`, `quantity`, `statementDate` |
| `GetTransactions` | `id`, `portfolioId`, `type`, `transactionDate` |
| `GetPortfolioDailyMetrics` | `id`, `portfolioId`, `statementDate` |
| `GetAssets`, `GetCashAccounts`, `GetInstruments`, `GetCryptoAssets` | `id`, `name`, `currency` |

Other fields exist. When you need a field you have not seen, fetch one row with
`top: 1` and no `select`, read the attribute names, then query again with a
narrow `select`. Do not invent field names.

## Recipes

- Active portfolios, minimal: `GetPortfolios` with
  `filter: "isActive eq true"`, `select: "id,name,currency"`, `orderby: "name asc"`.
- Find a portfolio by name: `GetPortfolios` with `filter: "name eq '<name>'"`,
  `select: "id,name,currency"`. If nothing matches, list active portfolios and
  ask the user to pick.
- Latest metrics for one portfolio: `GetPortfolioDailyMetrics` with
  `filter: "portfolioId eq <id>"`, `orderby: "statementDate desc"`, `top: 1`.
- Positions of one portfolio, newest first: `GetPositions` with
  `filter: "portfolioId eq <id>"`, `orderby: "statementDate desc"`, `top: 100`,
  `select: "id,assetId,quantity,statementDate"`.
- Transactions in a period: `GetTransactions` with
  `filter: "portfolioId eq <id> and transactionDate ge <from> and transactionDate lt <to>"`,
  `orderby: "transactionDate desc"`, `top: 100`, `count: true`.
- One asset: `GetAssetById` with `key: <assetId>`, `select: "id,name,currency"`.

## Paging

Results are paged at 1,000 rows. When the question needs everything, set
`count: true` on the first call, then page with `skip` in steps of `top` until
you have `count` rows. Tell the user when you stopped early.

## Errors and what to do

| Message | Meaning | Do |
| --- | --- | --- |
| "The upstream API returned HTTP 400 ..." | The query is malformed: wrong field name, quote or operator. | Fix the parameter and retry once. Never resend the same request unchanged. |
| "The upstream response exceeds the service size limit ..." | Too many rows or fields. | Add `select`, lower `top`, narrow `filter`. |
| "Tool arguments do not match the published contract." | Wrong type, for example a string in `top`. | Correct the type. |
| 401 or 403 | Not signed in or not authorized. | Tell the user. Do not ask for keys or tokens. |
| "The upstream result could not be established." | Transient upstream failure. | Retry once after a moment, then report. |
