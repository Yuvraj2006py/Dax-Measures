# Term Dashboard measures

Power BI DAX measures for the Canada Life term premium comparison (`lg_premiums`).

## Status

| Measure | File | Status |
|---|---|---|
| Median Price Advantage % | `median_price_advantage.dax` | Revised to use approval flags instead of a carrier list. Not yet validated against the model or the existing chart. |
| Median Price Advantage % (Shared, Symmetric) | `median_price_advantage_shared_symmetric.dax` | Draft. Not yet validated. Symmetric denominator; only scenarios shared by Canada Life and every approved competitor. |
| Cheapest Carrier Share % | `cheapest_carrier_share.dax` | Revised. Not yet validated. Every scenario with an approved quote; ties split; shares add to 100%. |
| Top 3 Placement Rate % | `top3_placement_rate.dax` | Draft. Not yet validated. Share of scenarios where Canada Life is among the three cheapest approved quotes. |
| Avg Rank (Main Comp) | `avg_rank_main.dax` | Draft. Not yet validated. |
| Avg Rank (All Comp) | `avg_rank_all.dax` | Draft. Not yet validated. |
| Gap to Cheapest (Main Comp) % | `gap_to_cheapest_main.dax` | Draft. Not yet validated. |
| Gap to Cheapest (All Comp) % | `gap_to_cheapest_all.dax` | Draft. Not yet validated. |
| Coverage (Main Comp) % | `coverage_main.dax` | Draft. Not yet validated. |
| Coverage (All Comp) % | `coverage_all.dax` | Draft. Not yet validated. |
| Comparable Scenario Count | `comparable_scenario_count.dax` | Draft. Not yet validated. |
| Win Rate | `win_rate.dax` | Draft. Not yet validated. |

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

- **Cheapest Carrier Share %:** for every scenario with at least one approved quote, the lowest approved premium is found across all approved carriers, Canada Life included. A carrier wins the scenario when its price equals that lowest price.
- **Ties split:** when several carriers tie for lowest, each gets an equal fraction of the win, so shares across all carriers add up to 100%.
- **No shared-scenario rule:** each carrier competes on every scenario anyone quoted. A carrier that didn't quote a scenario can't win it, so carriers that quote fewer scenarios have a lower ceiling.
- **Why it changed:** the first version only used scenarios every approved carrier quoted. That left very few scenarios, and tied carriers each scored 100%.

## Top 3 placement rate

- **What it shows:** how often Canada Life is one of the three cheapest approved quotes, meaning it sits near the top of an advisor's LifeGuide results. Average rank can hide this: always 4th and sometimes 1st, sometimes 8th give the same average but very different visibility.
- **Rank:** 1 + the number of competitors with a strictly lower approved premium. Ties count in Canada Life's favour, so a tie for 3rd is top 3.
- **Denominator:** scenarios where Canada Life has an approved quote. Competitors that didn't quote a scenario don't affect it.
- **Context:** any carrier filter is ignored, so it works on a card or in an age-by-face-amount heatmap.

## Canada Life Position: Main Comp vs All Comp

With one month of data, the Canada Life Position panel compares **main competitors** with **all competitors** instead of current with prior year.

- **Main Comp:** Industrial Alliance, Manulife, Sun Life, Equitable Life (the list in `LG Main Comparison to First`), approved rows only.
- **All Comp:** every approved carrier except Canada Life.
- **Comparable scenario:** Canada Life and at least one competitor in the set have an approved quote. No shared-scenario rule.
- **Avg Rank:** 1 + competitors in the set with a strictly lower premium, averaged. Ties favour Canada Life. Lower is better.
- **Gap to Cheapest:** median of (cheapest competitor − Canada Life) ÷ cheapest competitor. Negative = a competitor is cheaper.
- **Coverage:** share of scenarios where Canada Life is within 3% of the cheapest premium.
- **Reading the comparison:** All Comp includes every Main Comp carrier, so All Comp almost always looks the same or worse. The useful signal is the size of the drop, which shows how much pressure comes from carriers outside the main list. Avg Rank also has a larger field in All Comp (up to about 20 carriers against 5), so compare its drop with that in mind.

## Zero counts

`COUNTROWS` of an empty table returns BLANK, not 0, and Power BI hides a category whose value is BLANK.
Win Rate adds `+ 0` to its win count (Cheapest Carrier Share % sums fractional wins, which gives 0 rather than BLANK), so a carrier with comparable scenarios but no wins shows 0%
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
