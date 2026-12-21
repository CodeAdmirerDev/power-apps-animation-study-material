# 09 · How can one person have at most one current pass?

[← 08](08-formula-calculated-rollup.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [10 →](10-db-relationships-1tom.md)

A library keeps a list of members and a separate list of current library cards. A new member may be waiting for a card. Once a card is issued, the library wants to prevent a second current card for the same member.

## What is a relationship?

A **relationship** connects entries in two lists. Write a member number on a card and you can find the person it belongs to. In Dataverse, a field that points to another entry is called a **lookup**.

| Member | Current card | Does it fit the library rule? |
|---|---|---|
| Asha | C1 | Yes |
| Ravi | None yet | Yes |
| Meera | C2 and C3 | No |

## Why limit the connection?

Two current cards could let the same person borrow twice their allowance. A uniqueness rule can stop a second card from pointing to the same member.

**Try it.** Does stopping duplicate cards guarantee that Ravi gets one?

**Answer.** No. “At most one” allows zero. “Everyone must have one” is a separate requirement. The passport example below uses this same rule for an employer’s register of current documents.

## One-to-one relationships and unique keys

The employee directory should show every worker. A restricted register stores at most one current passport per worker. Some employees have no passport. How can both statements be true?

**Cardinality** describes how many records may be connected. In this example the exact rule from Employee to Current Passport is **zero or one**. From a saved passport to Employee it is **exactly one**, provided every write enforces the required link.

## Build the rule in parts

1. Keep Employee and Current Passport as separate tables. E101 is a readable business code. The employee row also has an internal GUID, a unique identifier that Dataverse assigns to the row.
2. Put an Employee **lookup** on Current Passport. A lookup stores a reference to a row. A normal lookup alone allows several passports to point to E101.
3. Require a populated lookup on every write path. A form is a screen for entering details. A rule on that screen alone may leave other ways to submit blanks.
4. Create an **alternate key** on that lookup and check that its index is active. This limits the number of passport rows using each nonblank employee reference.

| Attempt | Expected result | Why |
|---|---|---|
| Create E101 with no passport | Allowed | No child row is required by this key |
| Link fictional P1 to E101 | Allowed | First use of the employee reference |
| Link fictional P2 to E101 | Rejected | The same reference is already in use |
| Link P2 to E102 | Allowed if E102 exists and is unlinked | A different employee reference |

## Try changing the requirement

The business now needs expired passports too. Would adding a Current flag make the existing unique key accept two records?

**Expected answer.** No. The key still sees the same employee twice. Consider a separate history table or a history model with a controlled current reference. Give the restricted table its own access rules. Separation alone does not protect the data. Use fictional identifiers for practice.

## Replay the animation

Pause at Unique link. Try to add a second passport for the same worker. Which value repeats?

Watch for **Primary Key** → **Unique link** → **Protected**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/define-alternate-keys-reference-records)

---

[← 08](08-formula-calculated-rollup.md) · [All 18 lessons](../README.md) · [10 →](10-db-relationships-1tom.md)
