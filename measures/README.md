# Term Dashboard measures

Power BI DAX measures for the Canada Life term premium comparison (`lg_premiums`).

## Status

| Measure | File | Status |
|---|---|---|
| Median Price Advantage % | `median_price_advantage.dax` | Draft. Not yet validated against the model or the existing chart. |
| Average Rank | — | Not started |
| Coverage | — | Not started |
| Gap to Cheapest | — | Not started |

## Scenario definition

A scenario = (term, segment_code, risk_class, age, face_amount).

## Median Price Advantage % — assumptions to verify

- **Canada Life name.** The draft matches `carrier = "Canada Life"`. Confirm this against `carrier`, not `carrier_raw`.
- **`is_available` type.** The draft uses `= TRUE()`. If the column is text, the filter silently matches nothing.
- **Snapshot.** The draft uses the global latest `snapshot_date`. Confirm each carrier has rows in that snapshot. `extracted_at` has two values, so check whether it should be used instead.
- **Product choice.** The draft takes MIN across all products for each carrier. This may compare different products. Consider matching on product or product type.
- **Filters not applied.** `record_status` and `include_in_heatmaps` are not filtered. Match whatever the existing chart uses.
- **Naming.** `Comp_Prem` has no carrier filter removed, so on a chart axis it gives that carrier's price. Without an axis, it becomes the cheapest of all carriers, including Canada Life. Consider renaming it.

Expected sanity check against the existing chart: RBC ≈ +4.5%, Empire Life ≈ −3.8%. Not yet run.
