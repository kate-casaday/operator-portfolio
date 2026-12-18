# What happens when a patient changes their mind?

*Product decisions from the lab order prototype · Synthetic data, simulated messaging and booking*

I wanted to learn how much of the work of getting an order completed a small team could safely handle. I played the patient, flagged responses and specified what should happen next. Claude Code wrote the implementation and tests. Codex reviewed each version. The examples below show where I wanted the application to make a firm decision, and where I wanted a person to take over.

## 1. A patient opts out while a message is waiting

The patient asks where to get a blood draw. We queue locations. Then the patient texts STOP. The application records the reply and crashes before it processes it. After restart, a different patient asks for help, triggering a check of outgoing messages.

**Decision.** Check permission again at the point of sending. Processing only the newest request would let an older message leave after the patient withdrew permission.

The application processes pending replies before sending queued messages and checks the recipient and current permission again for each message. In the test, the first patient receives only an opt-out confirmation. A processing error on STOP also blocks ordinary outreach. A live provider could already have accepted a message, so I’d test delivery timing and receipts separately before launch.

[Send logic](../ocp/engine.py#L2739-L2777) · [Crash and recovery tests](../tests/test_round2.py#L40-L87)

## 2. A patient wants to move an appointment

The patient asks to reschedule. Our scheduling connection fails during cancellation. In an earlier version the patient could be told the change had succeeded. That would leave someone making plans around a booking we hadn’t changed.

**Decision.** Tell the patient the original appointment still stands, mark the cancellation as pending and send the issue to a person. The test deliberately breaks the scheduler and checks all three outcomes. I’d ask a partner to name the person responsible for reconciling that booking and how quickly the patient will hear back.

[Cancellation handling](../ocp/engine.py#L2395-L2407) · [Regression test](../tests/test_v5.py#L441-L450)

## 3. A patient says the order is no longer necessary

The patient may have newer information than the file we received. Continuing to text would ignore that information. Cancelling the order ourselves could erase work the clinician still wants done.

**Decision.** Pause outreach, leave the order intact and open a reconciliation task. In the test, ten days pass without a follow-up text. A replacement order from the partner allows the conversation to resume.

I’d also want to know when the partner’s data stops arriving. A system can keep sending new orders even when its results feed fails. The prototype checks the streams separately and raises an alert when results go quiet.

[Change of plan test](../tests/test_v5.py#L147-L163) · [Silent results feed test](../tests/test_feed_integrity.py#L383-L390)

## What I’d tackle before a pilot

1. **Prove the handoff.** The current clinician referral is a database record. Nobody receives it. I’d test delivery, acceptance, overdue routing and closure with the receiving team, including a shift change.
2. **Recheck the live model.** On September 23 the API rejected 55 classifier requests because the output schema was too complex. I’d simplify the schema and rerun the evaluation on approved examples. The local walkthrough uses a mock classifier. Its test results can’t answer that question.
3. **Exercise the actual integration.** Separate permission to read data, send messages and make bookings. Verify identity, authenticated access, consent, provider receipts and the ability to pause outreach. Require a security review and a supervised launch plan.
4. **Measure the work left for people.** I’d track unresolved cases, minutes per escalation and completion verified by the health system. A quiet queue could mean people received help or simply stopped replying.

[Partner data specification](partner-data-specification.md) · [Technical brief and limitations](technical-brief.md) · [Run locally](../README.md) · [Portfolio](../../README.md)
