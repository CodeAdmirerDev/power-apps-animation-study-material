# 02 · Do we need a new list, or can we use one we have?

[← 01](01-why-dataverse.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [03 →](03-table-ownership.md)

A shop keeps a product catalog. Each line describes one product. Now a customer brings back a broken fan. If you write “broken” beside the fan in the catalog, it looks as if every fan of that model is broken.

## What does a table represent?

A **table** is a list where every row describes the same kind of thing. The headings tell you what facts to collect. Before choosing a table, finish the sentence “One row stands for one ___.”

| List | One row stands for | Example |
|---|---|---|
| Products | One product model | Fan F7, ₹900 |
| Claims | One request for repair | Claim 26, fan F7, broken switch |

## Why does the choice matter?

If three customers return the same model, keep one product row and three claim rows. Each claim can have its own date and repair progress. Staff can still look up the model once.

**Try it.** A fourth customer reports a fault. Which list grows?

**Answer.** Add a claim. The catalog already describes the model. Next, decide whether the app can use the existing catalog where it is or needs its own copy.

## Table types: standard, custom, virtual & elastic

A shop already has 20,000 products in a database that uses SQL. **SQL** is a language used to ask a database for information and change it. A new app needs to show those products and collect warranty claims. Should both sets of records move?

A **table** describes one kind of thing. Two questions help you choose it. Does a suitable definition already exist? Where should the authoritative rows live?

| Option | What it means | Example |
|---|---|---|
| Existing standard table | A table that comes with Dataverse or an installed app | Account for a company, Contact for a person |
| Custom table | A definition your team creates | Warranty Claim with purchase date and fault |
| Virtual table | A connection lets you work with information kept in another system | Products that remain in SQL |
| Elastic table | Dataverse storage backed by Azure Cosmos DB for high-volume workloads | Device readings arriving continuously |

These labels overlap. For example, you can create a custom table using standard storage. “Custom” describes who defined it and “elastic” describes storage behavior.

## Trace a price change

A **provider** connects a virtual table to its source. Imagine a product costs ₹70. Someone changes it to ₹75 in SQL. A fresh virtual read can retrieve ₹75 directly. A copied catalog may continue to show ₹70 until the next successful sync. The copy also introduces a decision about which system is allowed to change the price.

## Try a provider checklist

List the operations a claims clerk needs. Include finding a product by code, filtering by category and submitting a claim. Mark which table handles each.

**Expected design.** Read and filter products through the provider if supported. Save the claim to its own table. A read-only product provider may be sufficient. Before promising a product editor, test updates, permissions and behavior when SQL is unavailable. Before choosing elastic storage, check supported relationships, transactions and query patterns against the workload.

## Replay the animation

Pause on Virtual. Which system should you update if a product name is wrong?

Watch for **Standard** → **Custom**  
Compare with **Virtual** → **Elastic**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/types-of-entities)

---

[← 01](01-why-dataverse.md) · [All 18 lessons](../README.md) · [03 →](03-table-ownership.md)
