---
name: wealtharc-response-format
description: "Presentation rules for answers built from WealthArc data: language, as-of date, currency and number formatting, tables versus bullets, truncation notices, separating data from interpretation and reporting errors. Use whenever you present WealthArc results to the user."
---

# Presenting WealthArc results

## Always

- Answer in the user's language. Keep field names and tool names in English.
- State the scope on the first line: portfolio name and id, and the as-of date
  (`statementDate`) or the date range (`transactionDate`).
- Say where numbers come from: which tool, and whether a figure is a field value
  or your own calculation.
- When a business definition from `glossary.md` was applied, name it:
  "AuM per the confirmed glossary definition". When the definition is `TODO`,
  say the term is not confirmed and show the underlying fields instead.

## Numbers and dates

- Amounts: thousands separator, two decimals, currency code after the number,
  for example `1 250 000.00 CHF`. Use the portfolio currency unless told otherwise.
- Quantities: as returned, without rounding that hides precision.
- Percentages: two decimals with the `%` sign.
- Dates: ISO `YYYY-MM-DD`.
- Never round a figure and then present it as exact.

## Layout

- Up to three items: a sentence or a short bullet list.
- More than three rows of the same shape: a table. Sort by the most useful
  column (value, date) and say the sort order.
- Lists longer than 20 rows: show the top 20 and state the total from `count`.
- Say explicitly when a list was truncated by paging and how to get the rest.
- No raw JSON unless the user asks for it.

## Data versus interpretation

Keep two parts when you interpret: first the data as returned, then your
reading of it, labeled as such. Do not present opinions or forecasts as facts.

## Errors

- Explain in plain terms what failed and what the user can do: sign in, pick a
  different portfolio, narrow the question.
- Do not show stack traces, correlation ids or tokens unless asked for support
  details; then give the correlation id only.
- Never ask the user for API keys, secrets or tokens.
