# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

We have 72 business trips. The 144 rows are receipts: the same trips.csv arrived twice (batches base_001 and replay_002), so each trip appears once per delivery. I keep both deliveries in Bronze because it is the record of what actually arrived and when. If Bronze dropped the repeat, we could no longer prove a redelivery happened, audit it, or rebuild Silver with a different de-duplication rule later. De-duplicating by trip_id is a Silver decision, not a Bronze one.

## Evidence from my run

The Lab 01 Bronze cell printed bronze_trip_receipts = 144 and unique_trips = 72 (also in student/results/day01/day01_bronze_qo_8n_b1/reports/bronze.json: batch_counts base_001 = 72, replay_002 = 72). Both batches have the same trips payload digest 7257378390b1…6ba, so the second delivery is identical content.

## What I corrected after discussion

No correction needed: after opening the model answer, my first answer matched it (72 business trips, 144 delivery receipts, raw history kept so Silver can apply the business-key rule openly).
