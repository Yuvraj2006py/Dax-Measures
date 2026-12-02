# Term Dashboard measures

Power BI DAX measures for the Canada Life term premium comparison (`lg_premiums`).

## Status

| Measure | File | Status |
|---|---|---|
| Median Price Advantage % | `median_price_advantage.dax` | Revised to use the approved competitor list. Not yet validated against the model or the existing chart. |
| Average Rank | — | Not started |
| Coverage | — | Not started |
| Gap to Cheapest | — | Not started |

## Approved competitor list

`ApprovedCarriers` is hard-coded in the measure: Industrial Alliance, Manulife, Sun Life, Equitable Life.
Update this list in one place when the approved set changes. Confirm whether the approved list should be
at carrier level (as coded) or product level.

## Scenario definition

A scenario = (term, segment_code, risk_class, age, face_amount).

## Median Price Advantage % — behaviour

- **Canada Life price:** cheapest Canada Life row per scenario, with `include_in_heatmaps = TRUE`, `is_available = TRUE`, `record_status <> "Invalid"`, at the latest `snapshot_date`. Product, carrier class and offering filters are removed.
- **Competitor price:** the same filters, restricted to approved carriers when no carrier is on the axis. When a carrier is on the axis, that carrier's price is used.
- **Non-approved carriers and Canada Life:** the measure returns BLANK, so they drop out of the chart.
- **Per scenario:** (competitor − Canada Life) / Canada Life. The measure is the median across scenarios.

## Assumptions to verify

- **Canada Life name.** Matched as `carrier = "Canada Life"`. Confirm this against `carrier`, not `carrier_raw`.
- **`is_available` type.** Uses `= TRUE()`. If the column is text, the filter silently matches nothing.
- **Snapshot.** Uses the global latest `snapshot_date`. Confirm each carrier has rows in that snapshot.
- **Product choice.** MIN across products per carrier may compare different products. The offering filters are removed to match the approved-rate logic in the existing `LG Main Comparison to First` measure.
- **Approved list level.** Carrier-level as coded. Confirm if it should be product-level.

Expected sanity check: RBC ≈ +4.5%, Empire Life ≈ −3.8% on the existing chart. The chart rows for non-approved carriers will disappear after this change. Not yet run.
