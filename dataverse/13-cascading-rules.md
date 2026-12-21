# 13 · If I remove a name, what happens to its receipts?

[← 12](12-polymorphic-lookups.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [14 →](14-business-rules.md)

Imagine a customer card with three receipts clipped to it. If someone takes the card out of the drawer, what should happen to the receipts? You could keep everything together, throw everything away or keep the receipts separately.

## What is a cascading rule?

In an app, a **link** connects each receipt to its customer. A **cascading rule** tells the app how an action on one entry affects the entries connected to it. Here the action is deleting the customer.

## Why decide in advance?

A cashier might think they are removing one old name. A rule could remove years of purchases at the same time. A different rule could leave the receipts in place but make it difficult to tell whose they were.

**Try it.** The shop must keep every receipt connected to the original customer. Which paper option fits?

**Answer.** Leave the card and receipts together. In the app, **Restrict** can block the deletion while receipts still refer to the customer. If the customer has stopped shopping, marking the card inactive may solve the real problem.

Use paper for this exercise. If you try the animation’s actions in an app, use only made-up records in a separate practice system.

## Cascading rules: Parental, Referential & Restrict

A customer has 50 orders. Someone deletes the customer. Will the orders disappear, stay linked or become hard to trace? The answer depends on the relationship’s **delete behavior**.

In this example the customer is the **parent** record and the orders are the **child** records. A **parental** relationship can propagate several operations. **Referential** behavior generally keeps records more independent. Inspect the setting for the specific action, since Delete, Assign and Share answer different questions.

## Predict before playing

Imagine three independent copies of the same fictional data. Assume permissions allow the operation and no other relationships or rules interfere.

| Delete behavior | Customer after the request | Orders after the request |
|---|---|---|
| Cascade All | Removed | All 50 removed |
| Restrict | Remains because related orders exist | All 50 remain linked |
| Remove Link | Removed | All 50 remain with an empty customer lookup, where allowed |

Removing a link changes reporting. An order can still contribute to revenue while disappearing from a report grouped by known customers. Restrict can preserve traceability when orders need to remain associated with the buyer.

## Try a paper simulation

1. Draw one parent card and two order cards. Connect the two orders to the parent.
2. For Cascade, cross out all three. For Restrict, leave the diagram intact and mark the request blocked. For Remove Link, erase only the lines and the parent.
3. Repeat for a sponsor and two events that can go ahead without sponsorship.

**Expected answer.** An optional sponsor lookup can suit Remove Link. Completed orders often need Restrict or a process that deactivates customers while retaining history. A delete rule on Customer does not independently prevent someone from deleting an Order directly. Test direct deletion separately. Use disposable sandbox rows if you try the exercise in an app.

## Replay the animation

Before Cascade, predict how many order rows survive. Replay with Restrict.

Watch for **Delete Cust** → **Cascade**  
Compare with **Restrict** → **Remove Link**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/configure-entity-relationship-cascading-behavior)

---

[← 12](12-polymorphic-lookups.md) · [All 18 lessons](../README.md) · [14 →](14-business-rules.md)
