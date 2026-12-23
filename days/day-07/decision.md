# Decision: commit, change or stop

Write this for the COO. She has five minutes. Start with the answer.

1. **My recommendation (one word: commit, change or stop), and the reason in one sentence:**
   **Change.** The handler would use the screens only after the amount check works on the real bill, so that has to be built into the real version first.

2. **What the handler showed us:**
   - Worked: C-1210 has no Approve button while the repair estimate is missing, and she chose to ask the customer for it. The 2-year waiting period on C-1208 was easy to see without searching.
   - Must change first: the amount check. The first prototype said C-1204's amounts matched, but the bill says Rs 1,30,350 and the claim is Rs 1,45,000, a difference of Rs 14,650. A handler who trusted the label would miss it. The real version must compare the claim with the total printed in the bill, not with what the AI says.

3. **Three checks before we spend money**

| Check | Answer / next step |
|---|---|
| Is faster claims handling one of the top five priorities? | Not confirmed. Ask the COO to confirm that turnaround time is a top-five business priority. |
| Can the COO approve the supervisor rule? | Ask the COO and the claims governance owner who can enforce the procedure's Rs 1 lakh rule, since the supervisor signed 166 claims of Rs 1 lakh or less. Confirm decision authority and the threshold before rollout. |
| Are we fixing the real bottleneck? | Day 6 query 4: 156 claims without missing documents averaged 77 minutes of work and 116 minutes of waiting, 193 minutes in total, about 60% waiting. The screens help the handler check a claim, but most of the time is waiting. The bigger savings come from removing the retyping and the unneeded supervisor signatures. |

4. **The outcome statement.**
   Reduce the average time for a claim from 193 minutes to 135 minutes for claims that have all their documents by 31st Jan 2027, without any increase in claims approved with a wrong amount.

   (135 is the careful promise: 193 − 17 minutes of retyping − 41 minutes of unneeded supervisor waiting. The best case from my Day 6 query 8 is 111 minutes, but some waiting may remain after a step is removed.)

5. **What the first real version must do:**
   - It compares the amount claimed with the total printed in the bill, and shows a warning with both numbers when they differ.
   - It never shows "Amount matches bill" until that check has been done.
   - While a document is missing, no one can approve. Above Rs 1 lakh, the claim goes to the supervisor.

6. **What is not built yet:** payment by Finance, the "flag amount to be checked" option, real claims data, the AI itself (the prototype uses ready-made answers), and saving anything.