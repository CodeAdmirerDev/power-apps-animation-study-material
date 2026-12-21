# 15 · Dataverse roles, business units and column security

[← 14](14-business-rules.md) · [All 18 lessons](../README.md) · [16 →](16-vs-sharepoint-sql.md)

A manager should see the team’s employee records. Only HR should read Salary. Start with two separate questions. Can the person read this row? If so, can they read this particular value?

## Learn the access layers

- A **security role** grants privileges such as Read or Update on a table. A person can receive privileges through several roles and teams.
- A **business unit** groups people and records for access decisions. For user or team owned records, Read depth can cover a user, a business unit, that unit and its children, or the organization.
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

Use fictional data. For each ordinary test identity, predict the grid, form and authorized API results for the same row. Test reading and updating independently. An administrator can have broader access and give misleading results.

**Expected outcome.** The India manager can read the employee without receiving the protected salary. If an API returns more data, check the caller’s actual identity, effective roles, team profiles and whether security is enabled on the intended column. Also check any separate report that copied the value.

## Replay the animation

Pause at Check read. Which two access checks must succeed before Salary can be returned?

Watch for **Privilege** → **Read scope**  
Compare with **Lock Salary** → **Check read**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/admin/enable-disable-security-field)

---

[← 14](14-business-rules.md) · [All 18 lessons](../README.md) · [16 →](16-vs-sharepoint-sql.md)
