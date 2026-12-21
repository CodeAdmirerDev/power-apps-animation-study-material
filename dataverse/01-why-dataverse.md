# 01 · What Dataverse provides

[All 18 lessons](../README.md) · [02 →](02-table-types.md)

An invoice clerk enters a bill on a phone. A reviewer opens it on a laptop. How can both apps agree on the amount and who may change it?

**Microsoft Dataverse** is a managed data platform for business applications. **Power Apps** is where you build the screens people use to work with that data. An **environment** groups resources such as apps and a Dataverse database.

| Building block | Invoice example |
|---|---|
| Table, a collection of similar records | Invoice |
| Row, one record | Bill INV-012 from Northwind |
| Column, a named piece of information with a type | Amount, stored as money |
| Lookup, a reference to another row | Supplier pointing to Northwind |
| Metadata, the description of that structure | Amount accepts currency values |

## Follow a save

1. A clerk enters ₹850. The app sends a request through an API, the interface software uses to talk to the service.
2. The service checks the caller’s permissions and applicable validation. If allowed, it saves one invoice row.
3. A reviewer opens a view of pending invoices, then a form for that row. Both screens use the same underlying record.

In the first animation, a team assembles storage, identity checks, an API and screens. In the second, defining the table supplies much of the shared structure. The maker still decides which roles can edit, which changes to audit and what goes on the reviewer’s screen.

## Try a two-person test

Draw a grid with Read and Update across the top and Clerk and Reviewer down the side. Give both Read on this invoice and only the clerk Update. Predict what happens if the reviewer opens a different app connected to the same table.

**Expected result.** With the same identity and no extra grants, the reviewer can still read and cannot update. If edits succeed, check which identity the second app actually uses and what its roles permit.

## Replay the animation

At Auto API, name one decision the maker still has to make before an invoice is visible.

Watch for **Build DB** → **Write API** → **Add extras**  
Compare with **1 table** → **Auto API** → **Built-ins**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/why-dataverse-overview)

---

[All 18 lessons](../README.md) · [02 →](02-table-types.md)
