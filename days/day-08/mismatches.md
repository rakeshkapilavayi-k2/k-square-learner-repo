# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** the `amount` column of the finance file is "the premium received, in rupees (for example 14800)".
- **What I saw (and the command):** `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` gives `MM-POL-23310,2026-27,1845000,10/06/2026,FP-88103`. The amount is 1845000. If that is rupees, Meena Pillai paid Rs 18,45,000 for a policy with a Rs 5,00,000 sum insured. Divided by 100 it is Rs 18,450, a believable premium. So the column is in paise, not rupees. Before I fixed `pull_claim.py`, it printed Rs 18,45,000 for C-1204.
- **What would go wrong if we trusted the guide:** every premium would look 100 times too big. A handler or program would see wrong amounts, and a check that compares premiums with other amounts would give wrong answers.

## Mismatch 2

- **System:** CustomerHub (its copy of `policy_start`)
- **The guide says:** `policy_start` in CustomerHub is a copy taken from PolicyMaster, kept up to date by IT, "so the two systems always show the same start date".
- **What I saw (and the command):** `python3 pull_claim.py C-1208`. CustomerHub says the policy MM-POL-28807 started on 2021-10-01. PolicyMaster says 01/10/2026. The day and month are the same, but the year differs by 5. The Finance file also shows a premium paid on 01/10/2026, which supports PolicyMaster's date. I trust PolicyMaster, because the guide calls it the trusted source for policies.
- **What would go wrong if we trusted the guide:** the claim is a Rs 3,40,000 knee replacement on 2026-11-20, and the policy has a 24-month waiting period for joint replacement. With PolicyMaster's date the surgery was 50 days after the policy started, so the waiting period is not served. With CustomerHub's date it looks like 5 years, so a handler would approve Rs 3,40,000 that the policy should not pay. My policy check also says OK for C-1208, because it does not compare the surgery date with the policy start date and waiting period.

## Mismatch 3

- **System:** PolicyMaster (the call limit)
- **The guide says:** 60 calls per minute, for all users together.
- **What I saw (and the command):** `python3 check_limit.py` calls PolicyMaster 15 times in a row. I ran it three times, and each time calls 1 to 10 were answered and calls 11 to 15 were refused with "429: TOO MANY CALLS. TRY LATER." So the real limit is 10 calls per minute, not 60.
- **What would go wrong if we trusted the guide:** our program makes one PolicyMaster call per claim. Meridian has about 25 handlers, and the branch offices share the same limit. On a busy Monday morning, the program would pass 10 calls within seconds and be refused. Handlers would see errors instead of claim pages, and if the program kept retrying, it would use up the calls that the branch offices need.