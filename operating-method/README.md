# How I assessed a risk-adjustment opportunity

[Start with the financial method](05-per-program-value-method.md) · [See why I withdrew an estimate](03-qa-gates-and-the-headline-that-was-an-artifact.md) · [Portfolio](../README.md)

In spring and summer 2026, I ran a 60-hour assessment for a large employed physician group. The client needed to know how often a condition documented by a physician failed to appear on a claim, and what closing a real gap would be worth.

A coding opportunity can look valuable simply because one system receives data later than another. I wanted the client’s analysts to be able to reproduce the result and challenge the assumptions behind it. They independently checked the analysis.

## How we divided the work

| Who | Responsibility |
|---|---|
| Me | Set the business question, specify each analysis, inspect the returns, reject unsupported figures and decide what to present. |
| Claude Code inside the client’s environment | Run the SQL and the CMS scoring model against the warehouse. Preserve the original results. |
| A second Claude session without warehouse access | Help prepare the instructions, check the permitted aggregate results, model the economics and draft the report. |

I managed the handoff between the two sessions. I kept the detailed data inside the client’s environment and worked through one batch at a time. We translated findings into dollars only after the counts reconciled.

## What I can share

The examples use a fictional medical group and illustrative figures. The client retained its data, SQL, analysis, report and handoff materials. I’ve included the method and review prompts so readers can see how the work was checked.

## Files

| File | What it holds |
|---|---|
| [01-engagement-shape.md](01-engagement-shape.md) | The two-instance setup, what each may see, and the standing rules every prompt carries |
| [02-evidence-labels-and-quote-safety.md](02-evidence-labels-and-quote-safety.md) | The eight evidence labels, the disposition index, and the rule that a figure is quotable only through the ledger row that names it |
| [03-qa-gates-and-the-headline-that-was-an-artifact.md](03-qa-gates-and-the-headline-that-was-an-artifact.md) | The day the first batch came back with a headline dollar range that was an artifact, how QA proved it, and the gate list that came out of it |
| [04-document-red-team-and-go-no-go.md](04-document-red-team-and-go-no-go.md) | How a client report gets from draft to safe to circulate, with the two prompts as templates |
| [05-per-program-value-method.md](05-per-program-value-method.md) | How a RAF point becomes dollars, by line of business, and why a blended rate is the first mistake in this field |
| [prompts/validation-framework.md](prompts/validation-framework.md) | Template: the evidence-label validation prompt |
| [prompts/batch-close.md](prompts/batch-close.md) | Template: a batch-close prompt with named outputs, labels, and stop conditions |
| [prompts/handoff-repo-build.md](prompts/handoff-repo-build.md) | Template: the spec for the analyst handoff repository |

All prompts use a fictional client, Northfield Medical Group, and illustrative figures.
