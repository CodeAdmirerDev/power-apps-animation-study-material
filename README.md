# Power Apps animation study material

## Microsoft Dataverse in 18 lessons

**First time here?** Start with [a shop register](dataverse/01-why-dataverse.md). You’ll learn what data means, how to read a table and why two people might need different access to the same information. No coding or spreadsheet experience is needed.

**Coming from an animation?** Choose the matching number below. Every lesson begins with an everyday question. Try answering the short exercise aloud, then check the answer. The second part connects the idea to Dataverse. You can leave the technical details for a second visit.

### Five words you can use straight away

Imagine a school attendance register.

| Word | What it means | In the register |
|---|---|---|
| Data | Facts we record | Asha was present on Monday |
| Table | A list organized under headings | Monday’s attendance list |
| Row or record | One entry in the list | Asha’s entry |
| Column | One kind of detail down the list | Attendance |
| Value | The actual answer in one box | Present |

Power Apps helps people build apps. Microsoft Dataverse gives those apps a shared place to store information and set rules about who can use it.

**Using TinkerGlyph?** Open the matching lesson, read the example, then use the replay prompt to predict the next step before pressing play. Each guide includes an exercise and a worked answer. You can also complete the whole sequence on paper without signing in to Power Apps or the animation pilot.

If you try the steps in an app, use made-up information in a separate practice system. Your table names, permissions and available features may differ from the examples.

### Foundations

- [01 · What is data, and where does an app keep it?](dataverse/01-why-dataverse.md) — What Dataverse provides
- [02 · Do we need a new list, or can we use one we have?](dataverse/02-table-types.md) — Table types: standard, custom, virtual & elastic
- [03 · Who is responsible for each entry?](dataverse/03-table-ownership.md) — Table ownership: User/Team vs. Organization
- [04 · How do you tell two people with the same name apart?](dataverse/04-keys-and-primary-name.md) — Primary name, GUID primary key & alternate keys
- [05 · What changed, who changed it and why?](dataverse/05-auditing-and-activities.md) — Auditing, change tracking & activity tables

### Columns and calculations

- [06 · Why do some boxes let you type and others give you a list?](dataverse/06-choices-and-autonumber.md) — Core columns, AutoNumber & Global Choices
- [07 · Why can the same date or amount mean different things?](dataverse/07-currency-and-datetime.md) — Currency & Date/Time behaviors
- [08 · How does an app work out a total?](dataverse/08-formula-calculated-rollup.md) — Formula (Power Fx) vs. Calculated vs. Rollup

### Relationships

- [09 · How can one person have at most one current pass?](dataverse/09-db-relationships-1to1.md) — One-to-one relationships and unique keys
- [10 · How can one person have many orders?](dataverse/10-db-relationships-1tom.md) — One-to-Many (1:M): Customer → Orders
- [11 · What if people can join several classes?](dataverse/11-db-relationships-mtom.md) — Many-to-Many (M:M): Students ↔ Courses
- [12 · How can one customer box accept a person or a company?](dataverse/12-polymorphic-lookups.md) — Polymorphic lookups: Customer, Owner & Regarding
- [13 · If I remove a name, what happens to its receipts?](dataverse/13-cascading-rules.md) — Cascading rules: Parental, Referential & Restrict

### Rules, access and app design

- [14 · How does an app know when to stop a mistake?](dataverse/14-business-rules.md) — Business Rules: scopes, power & hard limits
- [15 · Who can open a file, and which details can they see?](dataverse/15-security-model.md) — Dataverse roles, business units and column security
- [16 · Where should a team keep its shared list?](dataverse/16-vs-sharepoint-sql.md) — Dataverse vs. SharePoint Lists vs. Azure SQL
- [17 · How can the same order appear in three places?](dataverse/17-views-forms-and-odata.md) — Views, forms and the Web API
- [18 · How would you design a shop’s order book?](dataverse/18-schema-design-lab.md) — Designing a real schema: Order system lab
