# Does AI add value after you fix the handoff?

**Care concierge · Proposed pilot · December 2026**

**Illustrative economics.** This hypothetical case uses public benchmarks and fictional inputs. It contains no company or patient data. The pilot hasn’t been run.

[Read the investment memo](investment-memo.md) · [Explore the assumptions in the offline calculator](handoff-calculator.html)

A pharmacy confirms a prescription is ready. The patient has no way to get there. At the shift change, someone sees “ready” and closes the case. The patient still needs the medication.

**I’d fix ownership first.** Then I’d test whether AI drafting adds enough value to justify its cost.

## Define success before testing the tool

I’d group all calls about the same patient’s prescription access issue into one episode. Success means the patient or an authorized representative confirms receipt within 72 hours of the first request. Unreachable patients stay in the denominator. Urgent or clinical concerns go to the clinical team immediately.

Here’s the handoff I’d want in this fictional case.

> **2:10 pm · Pharmacy call** — Prescription ready for pickup.  
> **2:35 pm · Patient call** — No transportation. Callback promised by 4 pm.  
> **Open** — Check delivery options and call back. The current owner remains responsible until the next person accepts. Receipt is unconfirmed.

The queue tracks owners and deadlines and escalates overdue work. AI can draft a summary with a source and timestamp for each fact. A person checks and corrects it. Only staff can contact patients, accept responsibility or close cases.

## Separate the two investments

| Pilot group | What changes | What I’d learn |
|---|---|---|
| A · Current service | Existing workflow | How often do patients confirm receipt, and how much staff time does it take? |
| B · Structured handoff | Add an owner, callback deadline, explicit acceptance and overdue queue | B versus A measures the effect of changing the process. |
| C · Assisted handoff | Add a draft that a person checks against the original notes | C versus B isolates the value of AI after review and corrections. |

I’d time work across shifts and test drafts offline. With approvals and enough volume, I’d randomize patients within shift and barrier type and analyze by original assignment. With limited volume, I’d test A against B first.

## Price the work

**Labor.** [BLS, September 2026, Table 4](https://www.bls.gov/news.release/archives/ecec_12162026.htm) reports **$34.77 per hour** for private-sector office and administrative support in health care and social assistance, including $23.63 in wages and $11.14 in benefits. I’d price any change in clinical workload separately.

**Calls.** A [small prescription pickup study](https://www.jbclinpharm.org/articles/improving-post-discharge-medication-adherence-a-collaboration-between-an-academic-medical-center-and-a-communitypharmacy-chain.html) reported two to four minutes per call. I assume two calls at the three-minute midpoint, or six minutes in every group.

**Review and documentation.** I allow another six, three or two minutes for A, B and C respectively. These are hypotheses. A [study of AI-drafted patient replies](https://jamanetwork.com/journals/jamanetworkopen/fullarticle/2817615) found longer reading time and no significant reduction in reply time. I’d time the entire task, including corrections and discarded drafts.

### Illustrative monthly economics

Each column models 1,500 eligible episodes under one workflow. Volumes, receipt rates, task mixes and tool costs are assumptions.

| Measure | A · Current | B · Structured | C · Assisted |
|---|---:|---:|---:|
| Confirmed receipt within 72 hours | 60% | 68% | 70% |
| Confirmed receipts | 900 | 1,020 | 1,050 |
| Active staff minutes per episode | 12 | 9 | 8 |
| Staff hours | 300 | 225 | 200 |
| Monthly tools and oversight above baseline | $0 | $300 | $900 |
| Staff time at $34.77/hour plus recurring costs | $10,431.00 | $8,123.25 | $7,854.00 |
| **Administrative cost per confirmed receipt** | **$11.59** | **$7.96** | **$7.48** |

In this example, the structured handoff alone accounts for 75 of the 100 hours freed and 120 of the 150 extra confirmed receipts. That’s how much credit I’d mistakenly give AI if I compared C only with A.

### Can the team use the last minute?

If AI saves one minute per episode after review, it frees 25 hours a month. To cover the extra $600 monthly, staff must put **17.3 of those 25 hours** to productive use at the benchmark rate.

| Share of freed time the team can use | Time saving needed per episode to break even | Monthly value after $600 if drafts save one minute |
|---|---:|---:|
| 50% | 83 seconds | −$165.38 |
| 75% | 56 seconds | +$51.94 |
| 100% | 42 seconds | +$269.25 |

Break-even times round up to whole seconds. Monthly value equals hours freed × usable share × $34.77 less $600. At full use, an assumed $3,300 setup cost takes about 12.3 months to recover in capacity value. Payroll savings require a change in actual spending.

### Where Medicare enters the decision

I assume **$0 in additional payment per handoff or confirmed pickup**. I’d consider revenue only if the workflow frees qualified clinical staff in an existing chronic care management program to serve more eligible patients.

[MedPAC, Table 4-8](https://www.medpac.gov/wp-content/uploads/2026/03/Mar26_Ch4_MedPAC_Report_To_Congress_SEC.pdf#page=34) lists **$66.13** as the 2026 Medicare national nonfacility rate for CPT 99490. Local rates vary. [CMS requirements](https://www.cms.gov/medicare/payment/fee-schedules/physician-fee-schedule/care-management/chronic-care-management-services) include at least two qualifying chronic conditions, consent, a care plan, appropriate supervision and at least 20 minutes of qualifying work per patient per calendar month. Neither freed administrative time nor model runtime counts toward those minutes.

Assuming 90% collection and $10 in added expense per qualifying patient-month, each contributes $49.52. Covering $600 would require **13 additional patient-months** and at least **260 minutes of qualifying work**. I’d verify demand, eligibility and available clinical capacity before counting any revenue. I’d use this contribution instead of the labor value above to avoid double counting.

## What I’d take to the operating review

I’d ask where the freed minutes went. Did overtime fall? Did more patients receive medication, or did documentation improve? I’d audit open and closed cases, repeat contacts and escalations. A consequential false summary, wrong-patient disclosure or missed urgent escalation would pause the feature immediately.

**At 50% usable time, labor savings alone wouldn’t justify buying the AI feature. I’d keep the structured queue.** If the 30 additional confirmed receipts hold up, the remaining &#36;165.38 monthly cost works out to **$5.51 per extra confirmation** before setup. That’s the price I’d ask the team to weigh against other ways to help patients get their medication.

[Back to the operator portfolio](../README.md)
