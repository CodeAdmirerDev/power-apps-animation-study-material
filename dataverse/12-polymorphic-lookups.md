# 12 · How can one customer box accept a person or a company?

[← 11](11-db-relationships-mtom.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [13 →](13-cascading-rules.md)

A florist delivers flowers to Meera on Monday and to a hotel on Tuesday. Both receipts have a box marked Customer. The first points to a person’s contact card. The second points to a business record.

## What is a lookup?

A **lookup** is a field where you select an existing entry. The app remembers which entry you selected, even if its displayed name changes. A **polymorphic lookup** is the technical name for a lookup that can point to more than one kind of entry. For each receipt it still points to just one buyer.

## Why remember the kind of buyer?

A company may have a registered business name. A person may have a first name and a family name. The app needs to know which type of entry to open before it asks for a name.

**Try it.** Your address book has both a person named Rose and a shop named Rose. What must a receipt remember to open the right entry?

**Answer.** It needs the kind of list and the exact entry in that list. In Dataverse, a company is commonly stored as an **Account** and a person as a **Contact**.

## Polymorphic lookups: Customer, Owner & Regarding

A shop sells to Northwind Ltd and to Asha as an individual. The receipt needs one customer. How can a single field point to two kinds of records?

A reference to a specific record needs both the target type (which list) and the row identifier (which entry). The displayed name helps a person read it.

## Compare the two screens

With separate Company and Person fields there are four combinations. Both empty leaves no buyer. Both populated leaves two candidates. Only the two combinations with exactly one populated fit the requirement.

A built-in **Customer** lookup allows an Account or a Contact in a single field. It prevents two simultaneous targets. You still need a required-value rule if every sale needs a buyer.

| Lookup | Typical targets | Question it answers |
|---|---|---|
| Customer | Account or Contact | Who is buying? |
| Owner | User or owner team | Who owns this record? |
| Regarding | Supported activity targets, such as Account or Case | What is this call about? |

## Trace the report

1. Read the customer reference on the purchase and handle a missing value.
2. Inspect its logical target type. For developers using the Web API to request data, the lookup logical name annotation can tell the program which table to read.
3. For an account, read its company name. For a contact, read the person’s full name. Verify the caller can access the target.

## Try a confusing pair

A sole trader names their company Asha and also has a personal contact called Asha. Can a report group them by display text?

**Expected answer.** Group by target type and identifier. Display the name alongside the type for clarity. A change of spelling should leave the purchase linked to the same buyer. A blank display value also deserves investigation before assuming the customer was deleted.

## Replay the animation

At B2C Contact, name the target table before choosing a field to display. B2C means a business selling to an individual.

Watch for **2 columns**  
Compare with **B2B Account** → **B2C Contact**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/multitable-lookup)

---

[← 11](11-db-relationships-mtom.md) · [All 18 lessons](../README.md) · [13 →](13-cascading-rules.md)
