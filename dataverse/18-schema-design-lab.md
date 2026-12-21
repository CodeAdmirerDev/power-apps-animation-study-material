# 18 · Designing a real schema: Order system lab

[← 17](17-views-forms-and-odata.md) · [All 18 lessons](../README.md)

A customer buys two notebooks at ₹40 each and one pen at ₹20. A month later the notebook costs ₹55. Your task is to keep the original order at ₹100 while new purchases use the new price.

A **schema** is a blueprint for tables, columns, keys and relationships. Start with what one row means. A product is something you sell. An order is one purchase. An order line records one item at the terms of that purchase.

## Sketch the tables

| Table | One row represents | Important columns |
|---|---|---|
| Account | One customer organization | Required customer code with active alternate key, name |
| Order | One purchase | Account lookup, order number, status, currency |
| Product | One catalog entry | Product code, name, current price |
| Order Line | One item on an order | Order lookup, Product lookup, quantity, unit price at sale |

An account can have many orders. Each order can have many lines. A product can appear on many lines. This makes Order Line the connection between Order and Product, with room for quantity and price.

## Build and test a paper order

1. Match the customer by code. Create one draft order, for example ORD-0001. A format such as `ORD-{SEQNUM:4}` supplies a readable reference.
2. Add a notebook line and a pen line. Copy each agreed price into the line in the order currency. This **snapshot** preserves what was charged.
3. Calculate each line as quantity × agreed price. Add ₹80 and ₹20. Ignore tax and shipping for this exercise.
4. Post the order. Enforce rules on the server to protect posted orders and their lines against inappropriate changes or direct deletion.
5. Restrict deletion of accounts with orders and products with referenced lines. Check the behavior for deleting a draft separately.

## Acceptance test

Change the catalog notebook price to ₹55. Reopen the posted order, then create an identical new basket.

**Expected result.** The original remains ₹100. The new basket totals ₹130. If both show ₹130, look for a formula reading today’s catalog price. If posting depends on the exact total, validate the current lines before posting instead of assuming a background rollup has finished.

## Replay the animation

At Protection, explain which rule preserves the historical price and which prevents deletion.

Watch for **Customer** → **1:M Order** → **M:M Join** → **Protection**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/relationships-overview)

---

[← 17](17-views-forms-and-odata.md) · [All 18 lessons](../README.md)
