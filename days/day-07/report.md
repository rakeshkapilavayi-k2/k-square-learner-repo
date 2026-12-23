# Day 7 field report: would a handler use it?

## 1. Summary for the COO

My recommendation is **change**. I built three clickable screens and had a handler (played by an AI chat set up with Sunita's rules) try them. She liked two things: a claim with a missing document cannot be approved, and the waiting period on a new policy is easy to see. But she found one serious problem. The screens said the amounts matched when they did not: claim C-1204 was for Rs 1,45,000, and the bill says Rs 1,30,350. I fixed that in the prototype, but the real version must check amounts against the bill itself. The next step is to test with two of your real handlers.

## 2. What we showed

- **Screen 1, the claims inbox:** claims that are ready come first, with the longest-waiting at the top. Claims with missing documents are in their own group.
- **Screen 2, the AI summary:** the AI's one-line summary, labelled "AI draft: please check". It shows the amount claimed and the bill total side by side, next to the customer's documents.
- **Screen 3, the decision:** only the buttons allowed for the claim's status. Above Rs 1 lakh, the button says "Approve and send to supervisor".

All claims are made up, and every screen says it is a prototype. The three screenshots are in this folder.

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "The system must compare the actual document figures, not simply repeat the claimed amount in both columns." | The screen may say the amounts match only if the bill total in the documents equals the amount claimed. Otherwise it shows a warning with both numbers. | Open C-1204: the claim is Rs 1,45,000 and the bill is Rs 1,30,350. The screen must show a warning, not a match. |
| "Amount matches bill (according to the inbox)... I don't approve claims just because the inbox says the amounts match." | A claim must not show "Amount matches bill" unless the amounts were checked against the bill text. | Open the inbox. C-1204 must not show "Amount matches bill", while C-1201 and C-1203 still do. |
| "Where is the option to flag this discrepancy?" | When the amounts differ, the handler can mark the claim "amount to be checked". | Open C-1204. A flag is offered. (Not built yet.) |

Two honest notes on the test. First, her card already told her the bill says Rs 1,30,350, so this shows the difference is easy to spot once someone checks, not that she would find it alone. Second, she twice said the decision screen "already says Approved", but it said "Ready for assessment". I did not count that as a correction. An AI playing a handler can invent things, so I kept only what matched her three rules.

## 4. One wrong AI answer

Claim C-1204 (Meena Pillai, appendix surgery). The AI draft said the amount claimed and the amount on the bill were both Rs 1,45,000. The bill says net payable Rs 1,30,350, so the claim is Rs 14,650 higher. My first prototype repeated the AI's numbers, so the inbox showed "Amount matches bill" and ranked it first. In the improved prototype, both screens now show a red warning with both numbers, the inbox no longer says "match", and the claim dropped from first to fifth place. Claims with no bill total in their documents (C-1207 and C-1208) now show "Check needed · Bill total not found in documents". The real version will not trust the AI for amounts: it will compare the claim with the total printed in the bill and show any difference to a person.

## 5. The outcome statement

Reduce the average time for a claim from 193 minutes to 135 minutes for claims that have all their documents by [date to be agreed with the COO], without any increase in claims approved with a wrong amount.

The 193 minutes comes from my Day 6 query. The 135 is a careful promise: 17 minutes less for no retyping and about 41 minutes less from removing unneeded supervisor signatures.

## 6. How I used the AI coding tool

- One thing it got wrong or left out, and how I found it: The first build passed my functional checks (allowed buttons, inbox order, required reasons) but only checked whether the AI's claimed amount equalled the AI's bill amount. So C-1204 showed two matching Rs 1,45,000 boxes with no warning, although the bill says Rs 1,30,350, and "not found" bill boxes also showed in green. The handler walkthrough caught the C-1204 mismatch; I then noticed the green "not found" boxes when I checked the screens.
- The change request that worked best, word for word: "On the AI summary screen, never show an unverified or missing ('not found') AI bill amount in green—style it in amber warning instead. Add a 'Verify bill amount from document (Rs)' input and 'Save verified bill amount' button, highlight any difference from the claimed amount in rupees (e.g. Rs 14,650), and on the Decision screen show the handler-verified bill amount and disable 'Approve' and 'Approve and send to supervisor' whenever the bill is unverified or does not match the claimed amount."