# 18 · How would you design a shop’s order book?

[← 17](17-views-forms-and-odata.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md)

Take a blank sheet and draw a receipt. Write the customer’s name and order number at the top. Underneath, write down each item, the number bought and the price paid. You have already started planning a small app.

## What is a schema?

A **schema** is a plan for organizing information. It says what lists or **tables** you need, what facts or **columns** belong in them and how the entries connect. One entry in a table is a **row**.

## Why split a receipt into parts?

Ask what can change independently. A customer can place another order. An order can contain several products. The shop can change today’s price while a buyer keeps yesterday’s receipt.

| Paper item | What one entry means |
|---|---|
| Address book | One customer |
| Order book | One purchase |
| Catalog | One product for sale |
| Line on a receipt | One product bought as part of one purchase, with quantity and agreed price |

**Try it.** Asha buys three identical pencils at the same price and one eraser. How many purchases, product lines and individual items are there?

**Answer.** One purchase, two lines and four items. The pencil line carries a quantity of three. This is why a line needs its own quantity and price.

In the lab, a **key** identifies one entry. A **lookup** points from one entry to another. A **draft** is an unfinished order. A **posted order** is one the shop has finalized.

## Designing a real schema: Order system lab

A customer buys two notebooks at ₹40 each and one pen at ₹20. A month later the notebook costs ₹55. Your task is to keep the original order at ₹100 while new purchases use the new price.

Here the buyer is a business, so we use an Account for the customer. An **alternate key** lets the shop find that account by its unique customer code.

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
4. Post the order. Enforce rules in the shared system, called the server, to protect posted orders and their lines against inappropriate changes or direct deletion.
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
