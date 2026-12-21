# 01 · What is data, and where does an app keep it?

[All 18 lessons](../README.md) · [02 →](02-table-types.md)

Imagine you run a stationery shop. You write “Asha bought two notebooks in Hyderabad” in your register. **Data** means the facts you can record. Asha is a name, Hyderabad is a city and 2 is a quantity.

## How do you read a table?

A **table** organizes facts about one kind of thing under headings. Here, each entry describes one sale.

| Sale number | Customer | City | Item | Quantity |
|---|---|---|---|---:|
| 101 | Asha | Hyderabad | Notebook | 2 |
| 102 | Ravi | Pune | Pen | 3 |
| 103 | Asha | Hyderabad | Pen | 1 |

- Read **across** sale 101. The whole entry is a **row**, also called a **record**.
- Read **down** City. That is a **column**. It tells you the same kind of fact for each sale.
- Find the meeting point of sale 102 and City. That single box is a **cell**. Its **value** is Pune.

**Try it.** How many times did Asha shop here? How many items did she buy?

**Answer.** She made two purchases, in rows 101 and 103. Add the quantities 2 and 1 to get three items. Counting rows and adding quantities answer different questions.

## Why would a shop need Dataverse?

Imagine the cashier and delivery driver each keep a copy of the register. The cashier corrects Ravi’s city, but the driver still has the old copy. How can they work from the same information?

A **database** is an organized collection of information you can search and update. It can hold several related tables, such as Customers, Sales and Products. **Microsoft Dataverse** is a service that stores these tables and lets you set rules about who may see or change the information.

An **app** is a program someone uses to do a job. **Power Apps** is a Microsoft tool for making apps. A cashier can use a sales screen and a driver can use a delivery screen. Both can read the same saved sale in Dataverse. The driver only needs the details required for delivery.

**Remember the difference.** Power Apps is where you build the screens. Dataverse is where this example keeps the shared information and its rules.

## What Dataverse provides

An invoice clerk enters a bill on a phone. A reviewer opens it on a laptop. How can both apps agree on the amount and who may change it?

An **invoice** is a bill that lists what someone owes. The **supplier** provides the goods. An **environment** is a separate workspace for apps and their data. For example, a shop can keep practice bills separate from real bills.

| Building block | Invoice example |
|---|---|
| Table, a collection of similar records | Invoice |
| Row, one record | Bill INV-012 from Northwind |
| Column, a named piece of information with a type | Amount, stored as money |
| Lookup, a reference to another row | Supplier pointing to Northwind |
| Metadata, the description of that structure | Amount accepts currency values |

## Follow a save

1. A clerk enters ₹850. The app sends a request through an **API** (application programming interface), an agreed way for programs to communicate.
2. Dataverse checks whether the clerk is allowed to save and whether the bill meets the rules. If allowed, it saves one invoice row.
3. A reviewer opens a **view** (a list of bills awaiting review), then a **form** (a screen showing one bill). Both screens use the same underlying record.

In the first animation, a team assembles storage, identity checks, an API and screens. In the second, defining the table supplies much of the shared structure. The person building the app, called a **maker**, decides who can edit, which changes to record in the history and what appears on the reviewer’s screen. In the animation, DB means database.

## Try a two-person test

Draw a grid with Read and Update across the top and Clerk and Reviewer down the side. Give both Read on this invoice and only the clerk Update. Predict what happens if the reviewer opens a different app connected to the same table.

**Expected result.** Using the same account with no added permissions, the reviewer can still read and cannot update. If edits succeed, check which identity the second app actually uses and what its roles permit.

## Replay the animation

At Auto API, name one decision the maker still has to make before an invoice is visible.

Watch for **Build DB** → **Write API** → **Add extras**  
Compare with **1 table** → **Auto API** → **Built-ins**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/why-dataverse-overview)

---

[All 18 lessons](../README.md) · [02 →](02-table-types.md)
