---
name: wealtharc-portfolio-summary
description: "Step-by-step workflow for a portfolio overview in WealthArc, such as \"summarize portfolio X\", \"how is portfolio X doing\", \"what does X hold\" or \"prepare me for a client meeting about X\". Combines GetPortfolios, GetPortfolioDailyMetrics, GetPositions, GetTransactions and GetAssetById. Use for any multi-tool question about one portfolio."
---

# Portfolio summary workflow

Follow the steps in order. Read `wealtharc-odata-queries` for parameter syntax
and `wealtharc-response-format` for presentation.

## Steps

1. **Resolve the portfolio.** `GetPortfolios` with a `filter` on `name`,
   `select: "id,name,currency,isActive"`. If several match, ask. Keep `id`,
   `name` and `currency`.
2. **Latest metrics.** `GetPortfolioDailyMetrics` with
   `filter: "portfolioId eq <id>"`, `orderby: "statementDate desc"`, `top: 1`.
   The first call may omit `select` so you see which metric fields exist. The
   row's `statementDate` is the "as of" date for the whole summary.
3. **Positions as of that date.** `GetPositions` with
   `filter: "portfolioId eq <id> and statementDate eq <statementDate>"`,
   `top: 1000`, `count: true`. If `count` exceeds 1000, page with `skip`.
4. **Name the assets.** For the positions you will show, resolve `assetId` with
   `GetAssetById` (`select: "id,name,currency"`). Resolve only what you present,
   typically the largest 10 to 20 positions.
5. **Recent activity.** `GetTransactions` with
   `filter: "portfolioId eq <id> and transactionDate ge <today minus 90 days>"`,
   `orderby: "transactionDate desc"`, `top: 50`. Skip this step when the user
   asked only about holdings or value.
6. **Apply definitions.** For AuM, performance or asset categories, use
   `glossary.md` from `wealtharc-overview`. Apply only entries marked
   `confirmed` and name them in the answer. For `TODO` entries present the raw
   metric fields and say the business definition is not confirmed.
7. **Write the summary** in this order: header (portfolio name, id, currency,
   as-of date), key figures from metrics, holdings table, recent activity, open
   points (unconfirmed definitions, truncated lists, errors).

## Rules

- One as-of date for the whole summary. Do not mix positions from different
  statement dates.
- Report figures in the portfolio currency unless the user asks otherwise. If a
  position has a different currency, show it next to the amount.
- Anything you compute yourself (sums, shares, differences) is your calculation.
  Say so in one sentence.
- Never fill gaps with assumptions. A missing field is reported as missing.
- Stop and tell the user when a step fails after one retry. Do not continue with
  partial data silently.
