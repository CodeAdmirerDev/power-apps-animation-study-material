# 09 · One-to-one relationships and unique keys

[← 08](08-formula-calculated-rollup.md) · [All 18 lessons](../README.md) · [10 →](10-db-relationships-1tom.md)

The employee directory should show every worker. A restricted register stores at most one current passport per worker. Some employees have no passport. How can both statements be true?

**Cardinality** describes how many records may be connected. In this example the exact rule from Employee to Current Passport is **zero or one**. From a saved passport to Employee it is **exactly one**, provided every write enforces the required link.

## Build the rule in parts

1. Keep Employee and Current Passport as separate tables. E101 is a readable business code. The employee row also has an internal GUID.
2. Put an Employee **lookup** on Current Passport. A lookup stores a reference to a row. A normal lookup alone allows several passports to point to E101.
3. Require a populated lookup on every write path. A form requirement alone may leave other ways to submit blanks.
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
