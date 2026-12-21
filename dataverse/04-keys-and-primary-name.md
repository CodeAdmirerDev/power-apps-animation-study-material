# 04 · How do you tell two people with the same name apart?

[← 03](03-table-ownership.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [05 →](05-auditing-and-activities.md)

Imagine a teacher calling “Priya” and two students answering. A roll number solves the problem because each student in that class has a different one.

## What is a key?

A **key** is one fact, or a combination of facts, that identifies a single entry in a table. **Unique** means no two entries in that group share the same key.

| Class | Roll number | Name |
|---|---|---|
| 5A | 12 | Priya |
| 5B | 12 | Priya |

## Why does it matter?

If a teacher corrects a mark using only the name, the wrong child might get the correction. Even 12 alone is unclear across classes. Together, class and roll number find one student in this register.

**Try it.** If Priya in 5B changes her name, should the school create a second entry for her?

**Answer.** No. Find her existing entry using 5B and 12, then correct the name. At work, a stable employee number can serve a similar purpose when two systems exchange information.

## Primary name, GUID primary key & alternate keys

The payroll team, which handles staff pay, sends a correction for Priya Sharma. Two employees have that name. Updating the first search result could change the wrong person’s record.

| Primary name | Primary key, shortened here | Employee code |
|---|---|---|
| Priya Sharma | 7abe… | EMP-1042 |
| Priya Sharma | 98dc… | EMP-2081 |

The **primary name** helps people recognize a row. The **primary key** is the internal globally unique identifier (GUID) Dataverse uses to distinguish rows. An **alternate key** enforces uniqueness on another column or combination of columns so an external system can identify a row using values it already knows.

## Why two imports can disagree

Pause the first track after the search. Import A finds no EMP-1042. Import B checks before A saves and also finds nothing. Both can try to create the same employee. This timing problem is called a **race condition**.

## Design a repeatable import

1. Decide whether the code is unique across the company. If two payroll systems reuse numbers, include a source identifier in the key.
2. Clean up duplicates and reject missing codes in the import. Null key values can leave a gap in uniqueness enforcement.
3. Create the alternate key and wait for its index to become **Active**. An index is the structure that enforces uniqueness here.
4. Use an **upsert**, a request to update a matching row or create it if missing. Here is an optional technical example for someone connecting two programs through the Web API. The request starts with `PATCH cr1a_employees(cr1a_employeecode='EMP-1042')`. Substitute your actual entity set and logical column names.

## Try three messages

Send two fictional updates for EMP-1042 and one for EMP-2081 on paper. Both use Priya Sharma.

**Expected result.** Two employee rows remain. The second message targets the first row again. A unique key protects identity, but you still need a policy for older messages arriving late.

## Replay the animation

Pause before Fast upsert. Which code would you send if both employees changed their names?

Watch for **GUID only** → **Duplicates**  
Compare with **Define Key** → **Fast upsert**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/define-alternate-keys-reference-records)

---

[← 03](03-table-ownership.md) · [All 18 lessons](../README.md) · [05 →](05-auditing-and-activities.md)
