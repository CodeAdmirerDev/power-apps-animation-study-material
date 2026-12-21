# 10 · How can one person have many orders?

[← 09](09-db-relationships-1to1.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [11 →](11-db-relationships-mtom.md)

A bakery has one contact card for Asha. On Monday she buys bread. On Friday she orders a cake. The bakery needs both receipts and one reliable place to find her phone number.

## What does one-to-many mean?

One customer can have many orders. Each of these orders belongs to one customer. The two lists are connected by a **lookup**, a field that points from an order to the customer’s entry. The short label **1:M** means one to many.

## Why put the customer number on the receipt?

You can write the same customer number on each new receipt. There is no need to predict how many orders Asha will ever place. Her current phone number lives on her contact card, so staff can correct it in one place.

**Try it.** On Saturday she places another order. How many contact cards and receipts should the bakery have for her?

**Answer.** One contact card and three receipts. Keep each receipt’s date, items and agreed price on that receipt. Those facts belong to a particular purchase.

## One-to-Many (1:M): Customer → Orders

In the animation, Asha places three orders. The team wants one customer profile, all three receipts and room for the fourth order without editing the table definition.

**One-to-many** describes the relationship from one customer to many orders. **Many-to-one** describes the same relationship looking back from orders. The **parent** is Customer. The **child** is Order. A **lookup** on each child identifies its parent.

## Put the link where it can repeat

| Order | Customer lookup | Total |
|---|---|---:|
| 101 | C01 · Asha | ₹40 |
| 102 | C01 · Asha | ₹65 |
| 103 | C01 · Asha | ₹90 |
| 104 | C02 · Ravi | ₹30 |

Follow the first track and imagine a single Order field on Customer. Saving 102 could replace 101. Adding Order2 and Order3 only postpones the problem. In the second track a new purchase adds a row to Order. The lookup points to C01, so changing Asha’s displayed name leaves the link intact.

## Design the customer screen

1. Create the Customer lookup on Order. Enforce a value when every order needs a customer.
2. Add a **subgrid**, a related list displayed inside a form, to the customer screen.
3. Configure it to show orders related through that lookup. Check the selected view and the viewer’s Read access.

## Try a fourth purchase

Add order 105 for Asha worth ₹25. Predict the number of rows in each table and Asha’s total.

**Expected result.** The example still has two customers and now has five orders. Four belong to Asha, totaling ₹220. If only three appear, inspect the lookup on 105, the subgrid’s relationship, its filters and permissions. Creating another Asha record would split her history.

## Replay the animation

At Lookup FK, follow the reference from an order back to the customer. FK means foreign key, the link to a row in another table.

Watch for **1 slot**  
Compare with **1 Customer** → **Lookup FK** → **Many Orders**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/create-edit-1n-relationships)

---

[← 09](09-db-relationships-1to1.md) · [All 18 lessons](../README.md) · [11 →](11-db-relationships-mtom.md)
