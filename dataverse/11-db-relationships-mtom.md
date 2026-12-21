# 11 · What if people can join several classes?

[← 10](10-db-relationships-1tom.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [12 →](12-polymorphic-lookups.md)

Asha joins yoga and painting. Ravi also joins yoga. Start by asking two questions. Can one person join several classes? Can one class have several people? Here both answers are yes.

## What does many-to-many mean?

A **many-to-many relationship** connects two lists where either side can have several matches on the other side. The short label is **M:M**. To see it on paper, write one sign-up per line.

| Person | Class |
|---|---|
| Asha | Yoga |
| Asha | Painting |
| Ravi | Yoga |

## Why keep the sign-up itself?

Suppose Asha has paid for yoga but still owes the painting fee. A single “Paid” box beside her name would be misleading. A box beside Yoga would also be misleading because Ravi may still owe his fee. The payment belongs to one person’s sign-up for one class.

**Try it.** How many people, classes and sign-ups are shown?

**Answer.** Two people, two classes and three sign-ups. In the next example a sign-up is called an **enrollment**. A grade belongs to that enrollment just as the fee did.

## Many-to-Many (M:M): Students ↔ Courses

The animation uses two courses called Dataverse and Power Fx. Asha takes both, and Ravi takes Dataverse. Now the school needs to decide how to record the results.

## Decide what the connection means

If you only need a roster, a **native many-to-many relationship** lets Dataverse maintain pairs of linked records in an internal list of student and course pairs, called an intersect table. Adding and removing membership is straightforward. You cannot add your own Grade column to that hidden link.

When the connection has facts of its own, give it a name. An **Enrollment** is one attempt by a particular student in a particular course. It has two lookups, one to Student and one to Course. Each student and each course can now have many enrollment rows.

| Student | Course | Term | Grade |
|---|---|---|---|
| Asha | Dataverse 101 | 1 | A |
| Asha | Power Fx | 1 | B |
| Ravi | Dataverse 101 | 1 | B |
| Asha | Dataverse 101 | 2 | A+ |

## Follow a retake

Cover the Term column. The first and last rows now look like duplicate enrollments with competing grades. Putting Grade on Student would also mix Asha’s Power Fx result with her Dataverse result. Putting it on Course would mix Ravi’s result with Asha’s.

## Try a duplicate rule

Assume a student may take a course once per term. Which combination of fields can enforce that rule?

**Expected answer.** Require Student, Course and Term, then create a composite alternate key over all three supported columns. A **composite key** considers the values together. Wait until it is active. A second Term 1 entry for Asha and Dataverse 101 should fail. Term 2 remains valid.

If retakes within a term are allowed, include an attempt number or introduce a separate Attempt table. Let the rule determine what counts as a duplicate.

## Replay the animation

Pause at Add Grade. Which row should change if only Ravi’s grade was corrected?

Watch for **Hidden link** → **No Grade!**  
Compare with **2x 1:M** → **Add Grade**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/create-edit-nn-relationships)

---

[← 10](10-db-relationships-1tom.md) · [All 18 lessons](../README.md) · [12 →](12-polymorphic-lookups.md)
