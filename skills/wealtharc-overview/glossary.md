# WealthArc glossary

This is the one file where the product owner defines business terms for the
assistant. Each term has a status:

- `confirmed`: approved by the product owner; the assistant applies it.
- `TODO`: not approved yet; the assistant must say the definition is unconfirmed
  and ask the user how to treat the term.

Data-model terms below come from the connector's tool contract. Business terms
need a product decision. Edit this file in a pull request; a reviewer approves.

## Data model (from the tool contract)

| Term | Meaning | Status |
| --- | --- | --- |
| Portfolio | A client portfolio. Fields seen: `id`, `name`, `currency`, `isActive`. | confirmed |
| Position | A holding of one asset in one portfolio on a statement date. Fields seen: `id`, `portfolioId`, `assetId`, `quantity`, `statementDate`. | confirmed |
| Transaction | A booked event in a portfolio. Fields seen: `id`, `portfolioId`, `type`, `transactionDate`. | confirmed |
| Asset | Anything a position can hold. Subtypes exposed as separate tools: cash account, instrument, crypto asset. Fields seen: `id`, `name`, `currency`. | confirmed |
| Portfolio daily metrics | One row per portfolio per `statementDate` with the portfolio's daily figures. Fields seen: `id`, `portfolioId`, `statementDate`. Other metric fields exist; fetch one row without `select` to see them. | confirmed |
| Statement date | `statementDate`: the valuation date a position or metrics row refers to. "Latest" means the highest `statementDate` for that portfolio. | confirmed |

## Business terms (product owner decides)

| Term | Definition | Status |
| --- | --- | --- |
| AuM (assets under management) | TODO: state which metric field or which positions are summed, and whether Loans are excluded. Example wording once decided: "AuM = total portfolio value excluding positions of type Loan." | TODO |
| Loans | TODO: state how a loan appears in the data (asset type, transaction type or sign) so the assistant can recognize it. | TODO |
| Performance | TODO: state which metric field expresses performance and over which period by default. | TODO |
| Asset categories | TODO: state the categories to use when grouping positions (for example equity, fixed income, cash, alternatives) and how to map asset fields to them. | TODO |
| Active portfolio | `isActive eq true`. TODO: confirm that inactive portfolios should be hidden by default. | TODO |
