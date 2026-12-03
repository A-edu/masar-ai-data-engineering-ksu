# Day 5 reflection

## Question

Your BI fact table has 75 rows, while the AI feature table has three. Does this show that 72 trips were lost? Explain what a row represents in each table.

## My first answer

No, nothing was lost. The two tables count different things. In bi.fact_trips one row is one trip, so it has all 75. In ai.zone_hourly_features one row is one zone at one decision cutoff for one prediction hour. With 3 zones and a single cutoff and prediction hour, that's 3 rows, and each row summarises many trips (for example completed_trips_24h). Comparing their row counts is like comparing apples to fruit baskets. To check for loss you reconcile totals at a matching grain, and those do match: 75 trips and SAR 1,880.60.

## Evidence from my run

Lab 08 (reports/day05_serving_latest.json, day05_metrics.json): bi.fact_trips = 75 rows, ai.zone_hourly_features = 3 rows, ai.zone_hourly_labels = 3 rows (all target_trip_count NULL, UNOBSERVED). BI totals: Dammam 25 / 670.40, Jeddah 25 / 625.20, Riyadh 25 / 585.00 = 75 trips, SAR 1880.60. Checks fact_grain_75, group_grains_reconcile and gold_fact_totals_match are all true.

## What I corrected after discussion

No correction needed: after opening the model answer, my first answer matched it (the tables have different grains: one row per trip vs one row per zone, cutoff and prediction hour, so 3 feature rows are not lost trips).
