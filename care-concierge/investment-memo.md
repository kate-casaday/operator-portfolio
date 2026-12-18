# Should we pay for AI to draft shift handoffs?

**Decision memo for a CFO and clinical operations lead · Illustrative case · December 2026**

**Recommendation.** Test the structured handoff first. Defer the annual AI commitment. At the proposed price, even a team that uses every minute saved would fall $69 short of recovering the first year’s cost. I would reopen the decision if a trial shows a measurable improvement in medication access, a larger time saving or a lower price.

## What we’d be buying

A pharmacy can mark a prescription ready while a patient still has no way to pick it up. In the [proposed pilot](README.md), every open issue has an owner, a callback deadline and an explicit transfer to the next shift. AI adds a draft summary that staff check against the notes.

The investment question is what **the draft** adds. In this scenario, the handoff redesign alone accounts for 75 of the 100 monthly hours saved. A comparison against today’s workflow would give the vendor credit for work our team can do without the software.

## First-year economics

I modeled 1,500 eligible episodes a month and one minute saved per episode after review, including episodes where the draft goes unused. At the [BLS compensation benchmark](https://www.bls.gov/news.release/archives/ecec_12162026.htm) of $34.77 per administrative hour, that releases 300 hours a year. I count only the share the team can put to productive use.

The modeled incremental first-year cost is **$10,500**. That includes $3,300 for setup and $600 a month for the tool and oversight. Both workflows already incur the cost of the structured queue. I assume immediate adoption at the modeled volume, no additional reimbursement, no payroll reduction and no change in clinical staffing. A slower rollout would delay payback.

| Usable share | Hours used per year | Annual capacity value | Monthly value after fees | First year after setup and fees |
|---|---:|---:|---:|---:|
| 50% | 150 | $5,215.50 | −$165.38 | −$5,284.50 |
| **75%** | **225** | **$7,823.25** | **+$51.94** | **−$2,676.75** |
| 100% | 300 | $10,431.00 | +$269.25 | −$69.00 |

At 75% use, the first-year return on capacity is **−25.5%**. A positive monthly contribution can be misleading. Simple payback would take **63.5 months**, assuming unchanged volume, costs and utilization. A 12-month payback requires at least **81 seconds** saved per eligible episode, rounded up, or a monthly fee of **$376.93 or less** at the original one minute.

### What if the patient benefit justifies the expense?

Suppose the share of patients confirming receipt within 72 hours rises from 68% with the structured handoff to 70% with AI. That would mean 360 additional confirmations per year. At 75% use, the &#36;2,676.75 gap works out to **$7.44 per additional confirmation** in year one.

I’d compare that price with the next best use of the money, such as additional callback coverage. I’d also audit whether more patients got the medication or staff simply documented more responses. If the observed improvement is zero, there’s no extra outcome to price.

## What would change my decision?

| When | Owner and evidence | Decision |
|---|---|---|
| Before launch | Operations times the existing work and verifies the eligible population. Finance prices setup, training, integration, use and ongoing review. Clinical leadership sets escalation and quality requirements. | Agree on acceptable cost per additional confirmed receipt and the minimum useful improvement before seeing results. |
| First 30 days | Shift leads compare the structured queue with usual service. Reviewers check drafts offline for missed commitments, wrong patients and unsupported facts. | Fix workflow gaps first. Require approval before exposing staff to live drafts. |
| Days 31–90 | If volume permits and approvals are in place, compare the two handoff methods concurrently with randomized assignment. Record reviews, edits, discarded drafts and rework. Follow every eligible episode through its outcome window. | Pause for consequential errors. If results are too imprecise, extend measurement or stop. |
| Before renewal | Finance reconciles actual invoices and measured hours with the model. Operations shows where the time went. Clinical leads review missed escalations and outcomes by patient group. | Expand only if quality holds and the measured capacity or patient benefit warrants the cost. |

A usage-based quote belongs in the model as actual volume × cost per draft, including retries, plus fixed oversight. If payroll stays flat, any return in this example is the value of doing more work with the same team. A reduction in spending needs its own evidence.

**Try another set of assumptions.** [Download the calculator](handoff-calculator.html) using GitHub’s **Download raw file** button, then open it in a browser. It runs offline. All defaults are illustrative except the public wage benchmark.

[Workflow and sources](README.md) · [Separate lab order cost model](../order-completion/costs/workload_results.md) · [Portfolio](../README.md)
