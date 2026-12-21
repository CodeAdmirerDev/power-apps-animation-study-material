# 02 · Table types: standard, custom, virtual & elastic

[← 01](01-why-dataverse.md) · [All 18 lessons](../README.md) · [03 →](03-table-ownership.md)

A shop already has 20,000 products in SQL. A new app needs to show those products and collect warranty claims. Should both sets of records move?

A **table** describes one kind of thing. Two questions help you choose it. Does a suitable definition already exist? Where should the authoritative rows live?

| Option | What it means | Example |
|---|---|---|
| Existing standard table | A definition supplied with the platform or installed solution | Account for a company, Contact for a person |
| Custom table | A definition your team creates | Warranty Claim with purchase date and fault |
| Virtual table | A provider translates operations to an external source | Products that remain in SQL |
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
