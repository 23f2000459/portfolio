# portfolio


# Discovery Interview: AI for Lending Decisions

## Opening
"Before we dive into any AI solutions, I want to fully understand how your lending process currently works. My goal is to ensure we are solving the actual business bottleneck rather than just building a model based on assumptions."

## Main Questions
1. **Map the current process:** "Could you walk me through a typical loan decision end-to-end? I'm particularly interested in what data is reviewed, who gives the final sign-off, and the total turnaround time."
2. **Force them to pick ONE metric:** "If you look at your current dashboard, which specific metric is the most unacceptable right now—is it the Non-Performing Asset (NPA) rate, the approval turnaround time, or branch-to-branch inconsistency?"
3. **Quantify the target:** "What is your current baseline default rate, and what specific percentage reduction would your CFO consider a material success for this quarter?"
4. **Find the hidden cost:** "Out of the applicants you currently reject, do you have an estimate of how many were actually creditworthy but ended up going to a competitor?"
5. **Test consistency:** "If the exact same applicant profile is reviewed by two different branches, do they always reach the same decision? Have you ever measured the variance there?"
6. **Surface compliance drivers:** "In the past 12 months, has internal audit or the RBI flagged any concerns regarding bias, documentation, or explainability in your lending process?"

## Conditional Follow-ups

**Follow-up 1**
* **Trigger:** The stakeholder mentions wanting "better" decisions or "fewer defaults" when discussing their metrics.
* **Question:** "Are these defaults concentrated in one specific segment or geography, or are they spread evenly across your portfolio?"
* **Why:** Concentrated losses mean we might just need a targeted policy fix, not a full model rebuild—which changes the project's cost and timeline entirely.

**Follow-up 2**
* **Trigger:** The stakeholder mentions that the regulator (like the RBI) or an internal audit flagged an issue.
* **Question:** "Was the specific concern regarding discrimination, an inability to explain rejections, or a lack of an audit trail—and what is the exact deadline?"
* **Why:** Each issue maps to a different constraint (fairness audit vs. mandatory interpretability vs. MLOps), and this reveals whether compliance—rather than performance—is the actual driver of the project.

**Follow-up 3**
* **Trigger:** The stakeholder gives a vague answer, such as "we just want to modernise" or "we need to digitize our lending."
* **Question:** "Could you tell me about the last specific incident or rejected loan complaint that reached your desk?"
* **Why:** A concrete incident exposes the real, underlying trigger for the meeting and clarifies whether solving this issue actually requires an AI build at all.
