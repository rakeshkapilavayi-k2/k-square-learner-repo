# Day 8 field report: Meridian's systems

## 1. Summary for the COO

Four systems sit behind the claims team: ClaimDesk, CustomerHub, PolicyMaster and the Finance file. I wrote a script that pulls one claim from all four onto one page and ends with a policy check (OK or STOP). While testing it, I found that the IT guide, last updated in March 2022, is wrong in three places. The one thing to know before we build: we cannot rely on the guide alone. Each fact we use must be checked against the live system, and for each piece of data we must name one system we trust. The worst case I found is a claim that would have been approved when it should not be (see section 4).

## 2. The four systems, in one line each

- **ClaimDesk (claims system):** holds every claim and its status. We trust it for claims. It answers programs in JSON, and handlers update the status by hand (IT guide).
- **CustomerHub (customer records):** holds customer details and a copy of each policy's start date. We trust it only for contact details.
- **PolicyMaster (the old policy system, in use since 2009):** holds every policy: cover, members, sum insured and waiting periods. It answers in XML and was the slowest system, about 1 second per call against about 0.0 seconds for the others (from my script).
- **Finance file (from FinPay):** FinPay has no API, so every night at 2 am it puts a CSV file of premiums received in a shared folder (IT guide). Payments made today appear tomorrow.

## 3. The three mismatches, and why they matter for claims

1. **Finance amount.** The guide says the `amount` column is in rupees. For policy MM-POL-23310 the raw value is 1845000 (`grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`). That is paise: Rs 18,450. Read as rupees, every premium looks 100 times too big, and Meena Pillai would seem to have paid Rs 18,45,000 for a Rs 5,00,000 policy.
2. **CustomerHub start date.** The guide says CustomerHub's copy of the policy start date always matches PolicyMaster. For claim C-1208 (`python3 pull_claim.py C-1208`), CustomerHub says 2021-10-01 and PolicyMaster says 01/10/2026. Health policies have a waiting period before some surgeries are covered, so a wrong start date can change a claim decision.
3. **PolicyMaster call limit.** The guide says 60 calls per minute. I ran `python3 check_limit.py` three times. Each time, calls 1 to 10 were answered and call 11 was refused with a 429 error. So the real limit is 10 per minute. If our program calls PolicyMaster once per claim, about 25 handlers could hit the limit in seconds, and the branch offices share the same limit.

## 4. Trusted sources

We trust **PolicyMaster** for the policy start date. The guide names it the trusted source for policies, CustomerHub's date is only a copy, and the Finance file shows a premium paid on 01/10/2026, which agrees with PolicyMaster.

For C-1208, Sneha Kulkarni claimed Rs 3,40,000 for a knee replacement on 2026-11-20. Her policy has a 24-month waiting period for joint replacement. With PolicyMaster's date, the surgery came 50 days after the policy started, so the waiting period has not been served. With CustomerHub's wrong date, it looks like 5 years, and a handler could approve a claim that the policy should not pay.

One limit of my own work: my policy check says OK for C-1208. It checks that the claim is ready, the policy is active and a premium was paid, but it does not compare the surgery date with the waiting period. It also does not check whether the patient is covered, which matters for C-1203, where the patient is the customer's father.

## 5. What we still need from IT

I sent Farhan a message asking him to confirm three things: that the Finance `amount` column is in paise, which start date is correct for MM-POL-28807, and the real PolicyMaster call limit. We also need read-only access to the three systems and the finance folder, until 10 January 2027. Because only one person, Raghav Iyer, knows PolicyMaster well (IT guide), we should also ask Underwriting who covers when he is away.