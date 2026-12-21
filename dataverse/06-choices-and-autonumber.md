# 06 · Core columns, AutoNumber & Global Choices

[← 05](05-auditing-and-activities.md) · [All 18 lessons](../README.md) · [07 →](07-currency-and-datetime.md)

An order marked High becomes Low in a support report. Both teams used the number 1, but each attached a different meaning to it.

A **column type** defines what a field can hold. Use text for a description, a whole number for a count, currency for a price and a lookup for a link to a customer. A **choice** lets someone pick from named options. Each option has a stored numeric value and a displayed label.

## Decode the two lists

| Stored value | Orders priority | Tickets priority |
|---|---|---|
| 1 | High | Low |
| 2 | Low | High |

These are example values. A **local choice** belongs to one column. A **global choice** is a reusable definition. If both teams agree on priority, point both columns at the shared definition. If one team means delivery speed and the other means customer impact, keep separate definitions and document the mapping.

## Make a safe change

1. Map existing values by meaning. Moving the number 1 unchanged would reverse one team’s priority.
2. Add Urgent to the shared definition and publish the change.
3. Verify both apps can select Urgent and that previous High rows still mean High. Review reports and flows that compare numeric codes.

## Read the invoice number

An **autonumber** is generated text. In `INV-{SEQNUM:5}`, the sequence value 42 displays as INV-00042. The number 5 describes minimum padding. The row still has its own internal identifier.

**Try it.** A clerk sees INV-00042 followed by INV-00044. Can you conclude someone deleted a record?

**Expected answer.** No. A number can be reserved during a save that never completes. Investigate history separately. Use a suitable unique key for duplicate prevention and design any strict gap-free numbering process separately.

## Replay the animation

When Global list appears, predict which screens should offer Urgent after publishing.

Watch for **2 lists**  
Compare with **Global list** → **AutoNumber**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/autonumber-fields)

---

[← 05](05-auditing-and-activities.md) · [All 18 lessons](../README.md) · [07 →](07-currency-and-datetime.md)
