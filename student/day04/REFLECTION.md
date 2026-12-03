# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## My first answer

The 82-row candidate must be rejected as a whole. It can't be "mostly approved" by dropping the bad rows on the fly. The 7 invalid rows go to quarantine with a reason code each, so the steward can see what was wrong. Then a new 75-row candidate is built from the remaining rows and run through the quality checks again, as a separate validation. Only if that new candidate passes is it approved for downstream use. The failed 82-row candidate is kept for diagnosis, not deleted.

## Evidence from my run

Lab 06 (reports/day04_quality/53e6a69531564a74b3309fd9b439a6be/mixed_policy.json): input_rows 82, rejected_rows 7 (one each of MISSING_TRIP_ID, INVALID_FARE, UNKNOWN_DRIVER, INVALID_TIMESTAMP, INVALID_DURATION, INVALID_DISTANCE, INVALID_CITY), promote_allowed false. GX: mixed checkpoint failed, rechecked 75-row checkpoint passed, and the approved digest is 1321d375…, the same as Day 3's corrected Silver.

## What I corrected after discussion

No correction needed: after opening the model answer, my first answer matched it (reject the whole 82-row candidate, quarantine the 7 rows with reasons, and approve only a newly validated 75-row candidate).
