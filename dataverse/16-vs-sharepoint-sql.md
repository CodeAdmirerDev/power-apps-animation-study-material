# 16 · Dataverse vs. SharePoint Lists vs. Azure SQL

[← 15](15-security-model.md) · [All 18 lessons](../README.md) · [17 →](17-views-forms-and-odata.md)

A small team tracks equipment in a shared list. Six months later, several departments need to approve loans and keep purchase costs confidential. Should the team move the data?

A **data source** is the system that holds the records. A **connector** lets the app communicate with it. The best choice depends on the operations and access controls you need, the systems you already run and who will support them.

| Candidate | Useful starting point | Prove before choosing |
|---|---|---|
| SharePoint Lists | A straightforward inventory that a team already maintains | Required filters work at scale and sensitive information has appropriate protection |
| Dataverse | Related Equipment, Loan and Approval records in Power Apps | Roles, secured columns, capacity and licensing meet requirements |
| Azure SQL | Existing relational data, constraints and SQL expertise | Connector identity, database permissions, operations and licensing are understood |

## Watch for incomplete searches

**Delegation** means Power Apps asks the source to run a query. With a nondelegable expression the app may retrieve only a limited subset and calculate locally. A search could miss a matching asset even though the record exists.

Imagine a test set with the only orange laptop beyond the local processing limit. Search using the intended formula and verify that laptop appears. Inspect delegation warnings and connector support. A SharePoint list view threshold concerns query operations and is separate from a canvas app’s local limit.

## Try a design review

List three requirements in priority order. For example, restrict purchase cost, preserve loan history and route approvals. Give each option a pass, fail or needs evidence for each requirement.

**Expected recommendation.** For the original simple inventory, first evaluate the existing list. For the expanded workflow, prototype Dataverse with a secured cost column and related loan records. If a trusted SQL system already manages the same inventory, evaluate integration before copying it. Compare actual plan entitlements and maintenance costs before committing.

## Replay the animation

At Delegation, explain how an existing laptop could disappear from search results.

Watch for **Simple list** → **Delegation**  
Compare with **Dataverse** → **Azure SQL**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/delegation-overview)

---

[← 15](15-security-model.md) · [All 18 lessons](../README.md) · [17 →](17-views-forms-and-odata.md)
