# 13 · Cascading rules: Parental, Referential & Restrict

[← 12](12-polymorphic-lookups.md) · [All 18 lessons](../README.md) · [14 →](14-business-rules.md)

A customer has 50 orders. Someone deletes the customer. Will the orders disappear, stay linked or become hard to trace? The answer depends on the relationship’s **delete behavior**.

A **cascade** is an effect that an operation on one record has on related records. A **parental** relationship can propagate several operations. **Referential** behavior generally keeps records more independent. Inspect the setting for the specific action, since Delete, Assign and Share answer different questions.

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
