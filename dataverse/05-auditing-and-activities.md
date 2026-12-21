# 05 · Auditing, change tracking & activity tables

[← 04](04-keys-and-primary-name.md) · [All 18 lessons](../README.md) · [06 →](06-choices-and-autonumber.md)

A customer calls at 9:00. At 9:05 the credit limit rises from $5,000 to $50,000. At 9:10 a reporting system synchronizes. Each event answers a different question.

| Question | Feature | What to look for |
|---|---|---|
| Who changed the amount? | Auditing | A recorded edit, actor, time and available old and new values |
| Which records need refreshing? | Change tracking | Changes since the last successful synchronization |
| Why did someone call? | Activity | A phone call record with notes linked to the customer |

## Reconstruct the morning

**Auditing** records configured changes. Check the environment, table and relevant column settings before making a test edit. A reader also needs permission to inspect history. Switching auditing on today cannot reconstruct an unrecorded change from yesterday.

**Change tracking** helps another system stay current. Start with a complete read. Save the returned checkpoint, often called a delta link, after processing all pages successfully. On the next run request changes from there. If processing fails halfway, advancing the checkpoint early risks skipping records. Plan a fresh synchronization if the checkpoint expires.

An **activity** is a time-related interaction or task. A phone call has a subject and can point to a customer through **Regarding**. The timeline is the part of a form that displays related activities. An ordinary credit limit belongs on a business record.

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
