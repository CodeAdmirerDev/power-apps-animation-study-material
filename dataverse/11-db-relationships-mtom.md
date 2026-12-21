# 11 · Many-to-Many (M:M): Students ↔ Courses

[← 10](10-db-relationships-1tom.md) · [All 18 lessons](../README.md) · [12 →](12-polymorphic-lookups.md)

Asha studies Dataverse and Power Fx. Ravi also studies Dataverse. A student can join several courses and a course can have several students. This is a **many-to-many** relationship.

## Decide what the connection means

If you only need a roster, a **native many-to-many relationship** lets Dataverse maintain pairs of linked records in an internal intersect table. Adding and removing membership is straightforward. You cannot add your own Grade column to that hidden link.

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
