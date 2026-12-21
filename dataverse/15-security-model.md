# 15 · Who can open a file, and which details can they see?

[← 14](14-business-rules.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [16 →](16-vs-sharepoint-sql.md)

Imagine a staff directory. A manager needs employees’ names and work locations. The payroll team also needs their salaries. Giving everyone a complete copy would reveal private information.

## What is a permission?

A **permission** allows someone to do a particular thing, such as read or change information. A **role** groups permissions for a job. A **business unit** is a group within the organization, such as a regional office.

## Why check both rows and columns?

| Employee | Office | Salary |
|---|---|---|
| Asha | India | Private |
| Ravi | US | Private |

Read across Asha’s line. That **row** is her record. Now read down Salary. That **column** holds one kind of detail for each employee. “Private” is a label in this paper example. An actual app must enforce the restriction wherever people can request the data.

**Try it.** A manager may read India records but has no salary permission. Which name can they see in this example? Which salary?

**Answer.** They can see Asha’s name and neither salary. Opening a file and seeing every detail in it are separate decisions. Below, HR means the human resources team.

## Dataverse roles, business units and column security

A manager should see the team’s employee records. Only HR should read Salary. Start with two separate questions. Can the person read this row? If so, can they read this particular value?

## Learn the access layers

- A **security role** grants privileges such as Read or Update on a table. A person can receive privileges through several roles and teams.
- A **business unit** groups people and records for access decisions. For user or team owned records, Read depth (how far the permission reaches) can cover a user, a business unit, that unit and its children, or the organization.
- **Column security** limits access to supported sensitive fields. A column security profile can grant Read, Create and Update separately.

## Work through one record

Imagine a user-owned Employee row in the India unit and a secured Salary column. Assume ordinary users with no extra shares, hierarchy access or team grants.

| Reader | Can read this row? | Salary Read permission | Can read the salary? |
|---|---|---|---|
| India manager with unit Read | Yes | No | No |
| HR reader with organization Read | Yes | Yes | Yes |
| US manager with only US unit Read | No | Yes | No |

A column profile alone cannot open a record. Hiding Salary on one form only changes that screen. **Masking** displays a transformed value and has its own configuration. A denied value need not appear as asterisks.

## Try an access review

Use fictional data. For each ordinary test identity, predict the grid, form and authorized results from another program using the API for the same row. Test reading and updating independently. An administrator can have broader access and give misleading results.

**Expected outcome.** The India manager can read the employee without receiving the protected salary. If an API returns more data, check the caller’s actual identity, effective roles, team profiles and whether security is enabled on the intended column. Also check any separate report that copied the value.

## Replay the animation

Pause at Check read. Which two access checks must succeed before Salary can be returned?

Watch for **Privilege** → **Read scope**  
Compare with **Lock Salary** → **Check read**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/admin/enable-disable-security-field)

---

[← 14](14-business-rules.md) · [All 18 lessons](../README.md) · [16 →](16-vs-sharepoint-sql.md)
