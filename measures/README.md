# Term Dashboard measures

Power BI DAX measures for the Canada Life term premium comparison (`lg_premiums`).

## Status

| Measure | File | Status |
|---|---|---|
| Median Price Advantage % | `median_price_advantage.dax` | Revised to use approval flags instead of a carrier list. Not yet validated against the model or the existing chart. |
| Median Price Advantage % (Shared, Symmetric) | `median_price_advantage_shared_symmetric.dax` | Draft. Not yet validated. Symmetric denominator; only scenarios shared by Canada Life and every approved competitor. |
| Cheapest Carrier Share % | `cheapest_carrier_share.dax` | Draft. Not yet validated. Share of shared scenarios where the carrier has the lowest approved premium, Canada Life included. |
| Comparable Scenario Count | `comparable_scenario_count.dax` | Draft. Not yet validated. |
| Win Rate | `win_rate.dax` | Draft. Not yet validated. |
| Average Rank | — | Not started |
| Coverage | — | Not started |
| Gap to Cheapest | — | Not started |

## Approval rule

Approval comes from the data, not from a hard-coded carrier list. A row counts as approved when:
- `include_in_heatmaps = TRUE`
- `is_available = TRUE`
- `record_status <> "Invalid"`

Canada Life is never a competitor.

## Shared, symmetric median

- **Symmetric denominator:** the average of the two prices. A gap of the same size gives the same size of number whichever carrier is cheaper. The original measure divides by Canada Life's price, so the same gap gives different numbers depending on direction.
- **Shared scenarios:** a scenario counts only if Canada Life and every approved competitor have an approved price for it. Each carrier is judged on the same scenarios. This can remove many scenarios, so check the Comparable Scenario Count afterwards.

## Cheapest carrier share

- **Cheapest Carrier Share %:** for each shared scenario, the lowest approved premium across all approved carriers (Canada Life included) is found. The share is how often the selected carrier is at that lowest price. Ties count for each tied carrier. Blank when no carrier is in context.

## Zero counts

`COUNTROWS` of an empty table returns BLANK, not 0, and Power BI hides a category whose value is BLANK.
Cheapest Carrier Share % and Win Rate add `+ 0` to their win count, so a carrier with comparable scenarios but no wins shows 0%
instead of disappearing. A carrier with no comparable scenarios still returns BLANK, because `DIVIDE` by a BLANK denominator is BLANK.

## Tooltip measures

- **Comparable Scenario Count:** scenarios with an approved, priced row for both Canada Life and the competitor. Use it to judge how much weight a bar's median deserves.
- **Win Rate:** share of those scenarios where Canada Life is strictly cheaper. Ties are not wins. Shows how consistent the advantage is, not just its size.

## Scenario definition

A scenario = (term, segment_code, risk_class, age, face_amount).

## Median Price Advantage % — behaviour

- **Canada Life price:** cheapest approved Canada Life row per scenario at the latest `snapshot_date`. Product, carrier class and offering filters are removed, as in `LG All Comparison to First`.
- **Competitor price:** cheapest approved competitor row per scenario. With a carrier on the chart axis, that carrier's price is used. With no carrier, the cheapest approved competitor is used.
- **Blank cases:** the measure returns BLANK when the axis carrier is Canada Life, when the axis carrier has no approved rows, or when a scenario lacks either price.
- **Per scenario:** (competitor − Canada Life) / Canada Life. The measure is the median across scenarios.

## Assumptions to verify

- **Canada Life name.** Matched as `carrier = "Canada Life"`. Confirm against `carrier`, not `carrier_raw`.
- **Flag types.** `include_in_heatmaps` and `is_available` are compared to `TRUE()`. If either is text, the filter silently matches nothing.
- **Snapshot.** Uses the global latest `snapshot_date`. Confirm each carrier has rows in that snapshot.
- **Product choice.** MIN across products per carrier may compare different products.
- **Gap to Cheapest** can use the same approval rule, with a single cheapest competitor across all carriers.

Expected sanity check: once validated, compare the chart with the existing results. Not yet run.
