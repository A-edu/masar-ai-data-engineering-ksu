# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## My first answer

No, Silver should stay at 75. Silver is keyed on trip_id and holds one row per business trip. If the same late file arrives again, its three trip IDs (SYN_LATE001-003) already exist in Silver, so the MERGE finds a match for each and inserts nothing. Bronze records the extra delivery as three more receipts, but receipts are not trips. Counting 78 would mean double-counting three trips and SAR 81 of fares.

## Evidence from my run

Lab 03b scenario table (reports/day02_silver.json): late_batch = 147 receipts / 75 Silver rows at Delta version 1; intentional_redelivery = 150 receipts / 75 Silver rows, still version 1 with the same business digest 0d16e279…. dbt agreed: late = 75 rows and late_replay = 75 rows, both SAR 1875.60.

## What I corrected after discussion

No correction needed: after opening the model answer, my first answer matched it (Silver stays at 75 because the merge key trip_id already exists for the redelivered late trips).
