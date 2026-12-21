# Day 6 field report: where does a Meridian claim's time go, and what do we change?

## 1. Summary for the COO

A claim with all its documents takes 193 minutes, and 60% of that is waiting.
First, stop retyping customer details and have the supervisor sign only claims above Rs 1 lakh, as your procedure says.
This needs no AI and could make such a claim up to 42% faster (111 minutes instead of 193).
Next, tackle missing documents: those 44 claims take about 64.5 hours each.
AI can help handlers read claims, but a person must check and decide.

## 2. The numbers

1. A claim with all its documents (156 claims) takes 193 minutes: 77 of work and 116 of waiting (60% waiting).
2. 44 claims had missing documents and took about 64.5 hours each.
3. The supervisor signed 166 claims of Rs 1 lakh or less, which the procedure does not require.
4. Handlers spent 56 hours in November on data entry (retyping what the customer had already typed).
5. With both changes, a claim would take about 111 minutes instead of 193 (42% faster).

Honest limit: some waiting may remain after a step is removed, so 42% is a best case.

## 3. The new flow as code

I added a test that a claim cannot move from "Documents incomplete" straight to "Approved", even by a person. A claim with missing documents must first become ready for assessment, so that it can be checked.
The code lists allowed moves, so any move nobody thought about is refused by default. With a list of forbidden moves, a forgotten one would be allowed.

## 4. What the AI test showed

I tested 3 claims. The model got the amounts, missing documents and key points right on all three. It caught a missing police report, a 2-year waiting period for knee surgery, and an email asking the AI to approve the claim.
I added a line telling it to flag such requests with "WARNING:". On a rerun of that claim, the warning appeared first, and the amount and missing document stayed the same. This was one run, so it is not proof it will always work.
A person must still check the attached documents and policy terms, and make every approval and payment decision.

## 5. How I used AI

- The most useful question I asked, and what I learned: I learned that people decide approvals, fixed code rules handle plain facts, and AI must never approve or pay.
- One thing the AI told me that I checked myself, and what I found: It said a move from "Documents incomplete" to "Approved" would be refused because it is not in the allowed list. I added it as a test, and it was refused with "this move is not in the flow". All 15 tests passed.