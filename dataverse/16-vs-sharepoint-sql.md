# 16 · Where should a team keep its shared list?

[← 15](15-security-model.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [17 →](17-views-forms-and-odata.md)

An office lends laptops to staff. At first one person records who has each laptop. Later, several offices need the full borrowing history, and only a few staff should see purchase prices.

## What are the three options?

A **data source** is the place an app reads information from and saves it to. Think of the checkout screen as the counter and the data source as the register behind it.

- **SharePoint Lists** lets a team keep shared lists with named columns, such as Laptop and Borrower.
- **Dataverse** lets a team connect several tables and set rules about who can see or change records.
- **Azure SQL** is a Microsoft service for databases built from related tables. SQL is a language people use to ask a database questions and work with its contents.

## Why look at the work before choosing a tool?

A list showing the current borrower answers “Who has laptop 12 today?” Replacing the name each time makes it harder to answer “Who borrowed it in March?”

**Try it.** A laptop has been lent out five times. How many loans should you keep to answer both questions?

**Answer.** Keep all five loans, each with dates and a link to the laptop. Any proposed tool needs to handle that history and protect private details. The comparison below helps you decide what to test.

## Dataverse vs. SharePoint Lists vs. Azure SQL

The equipment team wants to choose where to keep its records. Start by checking what each option can do with examples of the team’s work.

A **connector** lets the app communicate with it. The best choice depends on the operations and access controls you need, the systems you already run and who will support them.

| Candidate | Useful starting point | Prove before choosing |
|---|---|---|
| SharePoint Lists | A straightforward inventory that a team already maintains | Required filters work at scale and sensitive information has appropriate protection |
| Dataverse | Related Equipment, Loan and Approval records in Power Apps | Roles, secured columns, capacity and licensing meet requirements |
| Azure SQL | Existing relational data, constraints and SQL expertise | Connector identity, database permissions, operations and licensing are understood |

## Watch for incomplete searches

**Delegation** means Power Apps asks the source to run a query, such as a search for all orange laptops. With a nondelegable expression the app may retrieve only a limited subset and calculate locally. A search could miss a matching asset even though the record exists.

Imagine a test set with the only orange laptop beyond the local processing limit. Search using the intended formula and verify that laptop appears. Inspect delegation warnings and connector support. A **canvas app** is an app where you arrange the screen yourself. Its limit on rows processed locally is separate from SharePoint’s limits on how much work a search can do.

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
