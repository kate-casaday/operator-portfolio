# What a health system still owns after it buys software

*Two anonymized implementation retrospectives · Medical group and national primary care network*

**Which patients are we responsible for today?** When I took over product at a national primary care network, we had already bought software to help us answer that question. We still couldn’t give every practice a reliable patient list. I decided to bring part of that work in-house.

I’d faced a related decision at a medical group where I was responsible for risk adjustment. Once we knew which patients were ours, how would we use a limited number of people to support their physicians?

## 1. Medical group · Which work deserves a physician’s time?

I was responsible for implementing a population health platform as our organization moved toward full capitation. The integration work took roughly two years. I also sourced, negotiated and implemented software that put coding support inside the electronic medical record physicians used during visits.

My six-person coding team reviewed encounters and worked directly with physicians. A long list of possible documentation gaps could consume every hour we had. A physician had even less time to spare. I had to decide where a conversation would be worth the interruption.

| Decision I owned | How we put it into practice |
|---|---|
| What gets reviewed first? | I prioritized charts by potential impact and set thresholds for direct physician support. |
| How do we maintain coverage? | I divided the work between the physician-facing team and an offshore vendor. I traveled to the vendor’s site to set service levels and work through implementation. |
| What do physicians see? | We published individual performance reports for roughly 700 physicians so feedback could extend beyond the cases we discussed in person. |

**What changed.** Across the risk-adjustment program, risk scores rose 13% year over year. That figure covers a broader program of software, staffing and physician engagement. I can’t attribute it to one vendor. To estimate the financial effect, I’d first need to [reconcile the underlying claims and price the change under each contract](../operating-method/05-per-program-value-method.md).

### Where the financial responsibility sat

I later owned profitability for a $343 million book covering 35,000 people across two fully capitated Medicare Advantage products and a Direct Contracting Entity. For the Medicare Advantage launches, I worked on third-party administrator selection, implemented the claims payment system and negotiated utilization management policy with the health plan.

I also wrote the successful Direct Contracting application and designed how we would manage submissions, compliance and payments across participating providers. An agreement on paper had to become a functioning payment process by launch day.

## 2. Primary care network · What should we bring in-house?

At the national network, we were trying to expand a model that placed care managers inside practices. The gaps in our eligibility files meant we could have a care manager ready to help and still lack a dependable list of people to contact.

I led the platform rollout as head of product. I built the team responsible for data ingestion, workflow and adoption, and reported progress, obstacles and options to the board. I set the roadmap around a question we could use across software and services. Which capabilities did every practice need us to own, and where could a partner do the work?

**Own the patient list.** We brought components of eligibility processing and the longitudinal patient record in-house. Every care model we were considering depended on that information. Taking responsibility for those components let us work on the underlying problem while the practices continued delivering care.

**Keep options open on service delivery.** Staffing every office with a care manager was difficult to scale. I evaluated virtual and telephone support alongside the in-office model. We still needed evidence that a different staffing model would work.

When I handed the product function to my deputy, I transferred responsibility for product decisions, workflow management and monitoring. Keeping the service running through the change was as important to me as making the change itself.

## What I’d ask at the next launch

I’d put one ordinary case and two exceptions in front of the customer, the clinical lead and the engineer responsible for the interface. Here’s the version I’d use for a hospital discharge workflow today. This is a proposed exercise.

| Ask the team to demonstrate | Evidence I’d want before expanding |
|---|---|
| A discharge reaches the receiving team. | Reconcile eligible discharges against accepted referrals. Explain every exclusion and every missing acknowledgment. |
| A patient’s record changes after referral. | Show which system can amend the record, what happens to queued outreach and who resolves a conflict. |
| The feed goes quiet during a shift. | Name the person who receives the alert, demonstrate the backup queue and reconcile missed cases after recovery. |
| The team believes the launch worked. | Show completed follow-up per eligible discharge, time to first contact, unresolved cases and staff minutes. Compare with a credible baseline and report who was missed. |

I’d end the meeting by asking the customer to name the person who will own the first missed handoff. If we can’t answer that, we have more work to do before launch.

[See the partner data specification for a different workflow](../order-completion/docs/partner-data-specification.md) · [Back to the portfolio](../README.md)
