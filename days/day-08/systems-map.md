# Meridian's systems map

## ClaimDesk

- **What it holds:** every claim: claim id, customer id, policy number, type, amount claimed, incident date, date received and status.
- **Trusted source for:** claims and their status.
- **Owner (who says yes to access):** Claims Operations. Technical contact: the IT team.
- **How we connect (ladder step and how):** step 1, official API. It answers in JSON: `GET /claims/{claim_id}` gives one claim.
- **How fresh is the data:** live when we call it. But the guide says handlers update the status by hand, so the status is only as current as the last handler update.
- **Does the IT guide match what you saw?** Yes for what I pulled: claims came back with the fields the guide lists. I found no mismatch here.
- **Exit plan:** (proposal, to confirm with Farhan) ask the IT team to keep the API stable and warn us before changing it. If it stops working, ask for a read-only export of claims.

## CustomerHub

- **What it holds:** customers: customer id, name, city, phone, the date they became a customer, and their policies, including a copy of each policy's start date.
- **Trusted source for:** customer contact details.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** step 1, official API. It answers in JSON: `GET /customers/{customer_id}` gives one customer.
- **How fresh is the data:** live when we call it, but the policy start date inside it is a copy that can be wrong.
- **Does the IT guide match what you saw?** No. The guide says the copied `policy_start` always matches PolicyMaster. For C-1208 CustomerHub says 2021-10-01 and PolicyMaster says 01/10/2026 (Mismatch 2).
- **Exit plan:** (proposal) use CustomerHub only for contact details, and never for the policy start date. If it stops working, handlers can use the details in ClaimDesk and PolicyMaster until it is fixed.

## PolicyMaster

- **What it holds:** every policy: holder, product, status, start date, sum insured, members covered and waiting periods.
- **Trusted source for:** policies and what they cover.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer, the only person who knows this system well.
- **How we connect (ladder step and how):** step 1, official API, but an old one. It answers in XML with dates as DD/MM/YYYY: `GET /policy?no={policy_no}`. The guide says do not write to it from any new program.
- **How fresh is the data:** live when we call it. Each call took about 1 second, much slower than ClaimDesk and CustomerHub (about 0.0 s).
- **Does the IT guide match what you saw?** Partly. The fields match, but the call limit does not. The guide says 60 calls per minute, and I measured 10 (Mismatch 3).
- **Exit plan:** (proposal) keep our calls under 10 per minute and ask Raghav about the limit and who else uses it. Because only one person knows the system, also ask Underwriting who covers when he is away.

## Finance file (from FinPay)

- **What it holds:** the premiums received this year, one row per payment: policy number, policy year, amount, date paid and receipt number.
- **Trusted source for:** money received.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** step 3, file drop. FinPay has no API for other teams, so every night at 2 am it puts a CSV file in the shared `finance-drop` folder, named `premiums_paid_YYYY-MM-DD.csv`.
- **How fresh is the data:** complete for the day before. Payments made today appear tomorrow.
- **Does the IT guide match what you saw?** No. The guide says `amount` is in rupees. For MM-POL-23310 the raw value is 1845000, which is paise: Rs 18,450 (Mismatch 1).
- **Exit plan:** (proposal) ask Finance to confirm the column units in writing and to tell us before they change the file layout. The nightly file is a fragile link, so also ask whether FinPay will get an API.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | The guide calls it the trusted source for claims and status. Handlers update the status by hand, so it can lag. |
| Customer's phone | CustomerHub | The guide calls it the trusted source for customer contact details. |
| Policy start date | PolicyMaster | It is the trusted source for policies. CustomerHub's copy was wrong for C-1208 (2021 against 2026), and the Finance payment date of 01/10/2026 agrees with PolicyMaster. |
| Premium paid | Finance file | It is the trusted source for money received. Divide the `amount` by 100, because it is in paise. |