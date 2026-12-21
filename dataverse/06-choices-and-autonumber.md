# 06 · Why do some boxes let you type and others give you a list?

[← 05](05-auditing-and-activities.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [07 →](07-currency-and-datetime.md)

Picture a paper delivery slip. There is a blank for the address, a box for the number of parcels and a place to tick Standard or Express. Each space asks for a different kind of answer.

## What is a column type?

A **column** is one heading repeated across all entries, such as Parcel count. Its **type** tells the app what kind of answer belongs there. On a screen, the place where you enter that answer is often called a **field**.

| Field | Example | Why this type helps |
|---|---|---|
| Address | Flat 2B | Text keeps letters and numbers together |
| Parcel count | 3 | A whole number lets staff add the parcels |
| Delivery speed | Express | A choice gives everyone the same spelling |
| Slip number | DEL-00042 | An automatic number saves typing a new reference each time |

## Why agree on the options?

If staff type “Fast”, “Urgent” and “Express” for the same service, searching for Express misses two slips. A shared list helps people count and compare entries.

**Try it.** A postcode starts with zero. Should the app treat it like a parcel count?

**Answer.** Store it as text. You need the exact code, including its first zero. Nobody needs to add two postcodes together.

## Core columns, AutoNumber & Global Choices

An order marked High becomes Low in a support report. Both teams used the number 1, but each attached a different meaning to it.

The animation focuses on two ways to save typing. A **choice** lets staff pick an option. The app can store a number for that option while showing staff a word. An **autonumber** gives a new entry a reference automatically.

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
