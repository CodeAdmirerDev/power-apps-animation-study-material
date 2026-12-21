# 17 · How can the same order appear in three places?

[← 16](16-vs-sharepoint-sql.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [18 →](18-schema-design-lab.md)

A restaurant has a board of open orders, a detailed kitchen ticket for each order and a delivery app that asks which orders are ready. Order 12 appears in all three places. The staff only entered it once.

## What is each one for?

| Everyday example | Name in the app | Job |
|---|---|---|
| Board | View | Show a list of selected orders |
| Kitchen ticket | Form | Show the details of one order |
| Delivery app asking for updates | Web API | Let another program request information using agreed instructions |

**API** stands for application programming interface. Think of it as an agreed way for programs to ask each other questions and receive answers. **OData** is a set of conventions for writing questions such as “Give me only the names of open orders.”

## Why use different ways to read the same data?

A cook needs the items on one order. A dispatcher needs a short list of orders waiting for delivery. Both can use the same saved information without retyping it.

**Try it.** Order 12 is complete and disappears from the open-orders board. Was it deleted?

**Answer.** It may still be saved. A **filter** is a condition for showing entries. Once the order is complete, it no longer matches the board’s filter. You can understand the next example by reading the two questions in words before looking at the code.

## Views, forms and the Web API

A sales rep sees a grid of active orders. Opening one row shows delivery details. Meanwhile an integration requests only order names. All three experiences can use the same table.

**Metadata** describes the table, such as the names of its columns. The code below uses those names to ask two questions. First, “Which order names may I see?” Then, “Which of those orders are active?”

## Read the request in parts

You can skip the code and go straight to the paper exercise. **GET** means “read”. This example uses the collection name (entity set) `cr1a_orders`, the logical column name `cr1a_name` and state code 0 for Active. Verify these values in your own environment before trying the examples.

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
