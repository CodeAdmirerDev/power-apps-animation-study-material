# 12 · Polymorphic lookups: Customer, Owner & Regarding

[← 11](11-db-relationships-mtom.md) · [All 18 lessons](../README.md) · [13 →](13-cascading-rules.md)

A shop sells to Northwind Ltd and to Asha as an individual. The receipt needs one customer. How can a single field point to two kinds of records?

A regular **lookup** points to one target table. A **polymorphic lookup** can refer to one row from a permitted set of tables. Think of the reference as a pair containing the target type and the row identifier. The displayed name helps a person read it.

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
2. Inspect its logical target type. For a Web API lookup, request the lookup logical name annotation where appropriate.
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
