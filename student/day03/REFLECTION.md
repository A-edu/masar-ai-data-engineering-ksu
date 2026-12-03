# Day 3 reflection

## Question

A fare was corrected from SAR 18 to SAR 23. If the same approved revision arrives again, should it become SAR 28? Explain why.

## My first answer

No, it should stay SAR 23. The correction is a revision, not a delta: revision 2 says "the fare for SYN_T0001 is 23", not "add 5". The merge compares source_revision for each trip_id. A newer approved revision replaces the row, but an identical revision that arrives again is just a replay, so nothing changes. Adding the SAR 5 again would make a single approved correction count twice. An older revision is ignored for the same reason.

## Evidence from my run

Lab 04a (reports/day03_transactions.json): SYN_T0001 = SAR 23.00 after the correction (Delta version 2). After the same revision was replayed (version 3) and a stale revision was delivered (version 4), the business digest stayed 1321d375… and Silver stayed at 75 rows totalling SAR 1880.60. Check replay_and_stale_delivery_preserve_values = true.

## What I corrected after discussion

No correction needed: after opening the model answer, my first answer matched it (the fare stays SAR 23 because an identical revision is a replay, not a second SAR 5 increase).
