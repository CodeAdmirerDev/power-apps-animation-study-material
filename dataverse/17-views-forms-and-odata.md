# 17 · Views, forms and the Web API

[← 16](16-vs-sharepoint-sql.md) · [All 18 lessons](../README.md) · [18 →](18-schema-design-lab.md)

A sales rep sees a grid of active orders. Opening one row shows delivery details. Meanwhile an integration requests only order names. All three experiences can use the same table.

A **view** selects rows, columns and sorting for a list. A **form** arranges fields and related records for a single row. **Metadata** describes the underlying structure. The **Web API** exposes data to authorized software. **OData** supplies conventions for requesting a particular set of rows and fields.

## Read the request in parts

Assume this fictional table uses the entity set name `cr1a_orders`, the logical column name `cr1a_name` and state code 0 for Active. Verify these values in your own environment before trying the examples.

```http
GET /api/data/v9.2/cr1a_orders?$select=cr1a_name
GET /api/data/v9.2/cr1a_orders?$select=cr1a_name&$filter=statecode%20eq%200
```

- **$select** requests particular columns. The response can still include the primary key and metadata.
- **$filter** narrows the rows. Here `%20` represents a space and `eq` means equals.
- **&** combines the two options. An API request does not automatically inherit the selected app view’s filter.

## Try the queries on paper

| Order | State | Visible to caller |
|---|---|---|
| A | Active | Yes |
| B | Inactive | Yes |
| C | Active | No |

**Expected result.** The first request can return A and B. The second returns A. Neither gives the caller access to C. To request another column, append its logical name after a comma in the select list.

If a recent order is missing, check the environment, caller identity, state and filter. Follow any returned next-page link before concluding that the record is absent. A form layout alone cannot secure a field.

## Replay the animation

At OData v4, point to the part that changes the columns and the part that changes the rows.

Watch for **Views/Forms** → **OData v4**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/query/overview)

---

[← 16](16-vs-sharepoint-sql.md) · [All 18 lessons](../README.md) · [18 →](18-schema-design-lab.md)
