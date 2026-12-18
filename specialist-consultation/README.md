# A weekend prototype for specialist consultations

*An anonymized account of how I built with AI in 2026*

In February, my physician co-founder and I started reviewing a set of ten sample cases for a second-opinion service. On the second case, we changed the answer we planned to judge the software against.

My co-founder wanted the assessment to make clear that observation was the primary plan and further testing was optional. A summary could preserve every medical term in the assessment and still change the decision by turning *could* into *should*.

## The weekend build and the first round of feedback

I wanted a primary care clinician to be able to ask a specialist a question in ordinary language. I designed the workflow and built the first working demo with Claude in Python and Streamlit. It had three steps.

1. **Intake.** A clinician pasted a case. GPT-4o organized the history and flagged missing information for review.
2. **Specialist review.** A subspecialist read the case and supplied the assessment.
3. **Return to primary care.** The model drafted a structured response with the recommendation, rationale and next steps.

An early reviewer pointed out that placing a referral could still be easier than using the product. That week I added dictation at both ends. Clinicians could edit the transcript before submitting it. I also added a screen comparing illustrative costs for different care paths. The demo gave us no measure of time or money saved.

**Where the work stopped.** We reviewed two sample assessments, accepting one and revising the other. Eight were still pending when the project ended in February. We were refining our examples. We hadn’t established that the model made this mistake or validated the software for clinical use. The code, cases and correspondence remain private.

## What changed over the year

### Spring and summer · Check what has to be true

On a [risk-adjustment engagement](../operating-method/03-qa-gates-and-the-headline-that-was-an-artifact.md), the analysis found matching diagnosis codes across two files but zero matches in the broader categories those codes belonged to. That was impossible under the mapping we used. One file included a prefix on the category numbers. The other didn’t. I pulled the financial estimate and made those consistency checks part of the work.

### September · Put the decision into the software

In a separate [lab order prototype](../order-completion/docs/technical-brief.md), I played the patient. One question shows how much my approach had changed.

> Why did the doctor order this?

I specified the behavior. Claude Code wrote the implementation and tests. Codex reviewed each version. Here’s what a reader can check in the synthetic tests.

| Evidence available | What the application must do |
|---|---|
| A note exists but no clinical reviewer has approved the explanation. | [Acknowledge the gap and offer a route to the care team.](../order-completion/tests/test_v5.py#L96-L101) |
| A clinical reviewer has approved the passage. | [Quote the passage with the author and date.](../order-completion/tests/test_v5.py#L102-L111) |
| The source later changes and no longer contains the approved passage. | [Stop using it, even though someone previously approved it.](../order-completion/tests/test_v5.py#L351-L367) |

The last case matters to me. Approval was a decision about a particular piece of evidence. Once the evidence changed, the software had to check again. I could also [turn feedback into a repeatable check](../order-completion/tests/test_v5.py#L271-L287). The prototype has 257 automated tests. Messaging and booking were simulated.

### December · Decide whether the AI earns its cost

In a [proposed care concierge pilot](../care-concierge/README.md), I separated the effect of fixing a shift handoff from the effect of adding AI drafting. I’d measure how many patients confirmed receipt of their medication and how much staff time remained after checking and correcting drafts. The economics are illustrative.

## The test I’d write now

If I rebuilt the February demo, I’d start with two fictional assessments that differ by a few words.

| Specialist’s wording | What I’d check in the draft |
|---|---|
| “We could consider an additional test.” | The test stays optional and never appears on a required task list. |
| “I recommend an additional test.” | The recommendation remains explicit and attributed to the specialist. |

I’d ask the specialist to approve those expectations before building the screen. Then I’d rerun both cases every time the prompt or model changed.

[Back to the operator portfolio](../README.md)
