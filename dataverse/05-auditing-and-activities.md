# 05 · What changed, who changed it and why?

[← 04](04-keys-and-primary-name.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [06 →](06-choices-and-autonumber.md)

A shopkeeper sees a new amount in a customer’s account. The old amount has been rubbed out. The current figure answers “How much?” but gives no clue about yesterday.

## What kinds of history can we keep?

Imagine three notes beside the register.

| Note | What it helps you do | Dataverse term |
|---|---|---|
| “Ravi changed 500 to 700 at noon.” | Check who edited a value and when | Auditing |
| “Account 42 changed since the last copy.” | Find records that another system needs to refresh | Change tracking |
| “Customer phoned to request a higher limit.” | Remember a conversation or task | Activity |

## Why keep these separate?

An edit history can show that Ravi changed the amount. It cannot tell you what the customer said unless someone recorded the conversation. A list of changes for another system may only need to say which accounts to fetch again.

**Try it.** The manager wants to know who entered 700. Would a note about the phone call settle that?

**Answer.** No. Check the edit history if it was enabled. The person who answered the phone may have asked someone else to enter the amount.

## Auditing, change tracking & activity tables

A customer calls at 9:00. At 9:05 the credit limit rises from $5,000 to $50,000. At 9:10 a reporting system **synchronizes**, meaning it brings its copy up to date. The credit limit is the most the customer may owe. Each event answers a different question.

| Question | Feature | What to look for |
|---|---|---|
| Who changed the amount? | Auditing | A recorded edit, actor, time and available old and new values |
| Which records need refreshing? | Change tracking | Changes since the last successful synchronization |
| Why did someone call? | Activity | A phone call record with notes linked to the customer |

## Reconstruct the morning

**Auditing** records configured changes. Check the environment, table and relevant column settings before making a test edit. A reader also needs permission to inspect history. Switching auditing on today cannot reconstruct an unrecorded change from yesterday.

**Change tracking** helps another system stay current. Start with a complete read. Save the returned checkpoint, often called a delta link, after processing all pages successfully. On the next run request changes from there. If processing fails halfway, advancing the checkpoint early risks skipping records. Plan a fresh synchronization if the checkpoint expires.

An **activity** is a time-related interaction or task. A phone call has a subject and can point to a customer through **Regarding**. **Regarding** tells you which record the call was about. The timeline is the part of a form that displays related activities. An ordinary credit limit belongs on a business record.

## Try a missing-history investigation

The updated amount appears in the report but the call is missing from the customer timeline. Does the successful sync prove the call was attached?

**Expected answer.** No. Inspect whether the call was saved, which row Regarding references, whether the timeline includes phone calls and whether the viewer has access. Even a matching timestamp alone cannot establish why the amount changed.

## Replay the animation

At Delta token, decide whether the token could tell you why the customer called.

Watch for **Audit log** → **Delta token**  
Compare with **Activity** → **Fixed schema**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/admin/manage-dataverse-auditing)

---

[← 04](04-keys-and-primary-name.md) · [All 18 lessons](../README.md) · [06 →](06-choices-and-autonumber.md)
