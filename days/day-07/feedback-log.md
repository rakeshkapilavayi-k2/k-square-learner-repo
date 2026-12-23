# Feedback log: what the handler taught us

One row for each stop, surprise or correction. Write it in the handler's own words first, then turn it into a rule.

**Handler played by:** an AI chat, using the handler card   **Version tested:** my own

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| Example | C-1210, decision | "It lets me approve without an estimate?" | While a document is missing, no one can approve | Open C-1210, go to the decision screen. There is no Approve button |
| 1 | C-1204, AI summary | "The system must compare the actual document figures, not simply repeat the claimed amount in both columns." | The screen may say the amounts match only if the bill total in the documents equals the amount claimed. Otherwise it shows a warning with both numbers. | Open C-1204. The bill total is Rs 1,30,350 and the claim is Rs 1,45,000. The screen must show a warning and must not say the figures match |
| 2 | C-1204, inbox | "Amount matches bill (according to the inbox)... I don't approve claims just because the inbox says the amounts match." She picked C-1204 first because of that label, and the label was wrong. | A claim must not show "Amount matches bill" unless the amounts were checked against the bill text. | Open the inbox. C-1204 must not show "Amount matches bill". Claims whose bills do match, such as C-1201 and C-1203, still show it |
| 3 | C-1204, summary | "Where is the option to flag this discrepancy? I wouldn't proceed until this is resolved." | When the amounts differ, the handler can mark the claim "amount to be checked". | Open C-1204. A flag is offered. (Not built in this version) |

**The wrong AI answer she found, and what the real version will do about it:**
For C-1204 the AI draft said both amounts were Rs 1,45,000, but the bill's net payable is Rs 1,30,350 (the claim is Rs 14,650 higher). The prototype repeated the AI's numbers, so it showed a match that did not exist. The real version will not trust the AI for amounts. It will compare the claimed amount with the total from the bill document, show both numbers, and highlight any difference for a person to resolve.

**The one change I made (Job D), and the result of my test case:**
Change: "On screen 2 and in the inbox, do not say the amounts match just because the AI draft says so. Compare the amount claimed with the total printed in the bill text under 'documents'. If they differ, show a red warning with both numbers. Do not change anything else."
Result: The test case passed. C-1204 now shows a red warning with both figures (claimed Rs 1,45,000, bill Rs 1,30,350, difference Rs 14,650), and the inbox no longer says "Amount matches bill" for it. C-1204 dropped from first place to fifth. C-1201, C-1203, C-1206 and C-1209 still show "Amount matches bill total". C-1207 and C-1208 now show "Check needed · Bill total not found in documents".