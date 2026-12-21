# 08 · How does an app work out a total?

[← 07](07-currency-and-datetime.md) · [All 18 lessons](../README.md) · [Table basics](01-why-dataverse.md) · [09 →](09-db-relationships-1to1.md)

A shop sells biscuits in boxes. Each box has 10 biscuits. You buy three boxes, so the assistant works out 3 × 10 = 30 biscuits. Then you buy two loose biscuits. Your whole purchase now contains 32.

## What are the two calculations?

A **formula** is a reusable instruction for working something out. A **line** is one entry on a receipt. A **rollup** combines values from several related entries into a summary.

| Step | What you look at | Result |
|---|---|---|
| Multiply boxes by biscuits per box | One line | 3 × 10 = 30 |
| Add biscuits from both lines | The whole receipt | 30 + 2 = 32 |

## Why separate them?

When the customer changes three boxes to four, you want the line and the receipt total to reflect the change. If someone types both answers by hand, it is easy to update one and forget the other.

**Try it.** With four boxes and two loose biscuits, what should the line and the final total show?

**Answer.** The box line has 40 biscuits. The whole receipt has 42. In the animation, you’ll also see why a summary may take a little time to catch up.

## Formula (Power Fx) vs. Calculated vs. Rollup

A warehouse sells packs of 40 items. The clerk needs units per order line and the total units actually shipped. These sound alike until a shipment is only partly fulfilled.

## Identify the inputs

A **formula column** uses Power Fx, a way of writing calculations using column names. A **calculated column** uses a separate calculation designer. Both can express suitable row calculations, with different supported functions and data types. A **rollup** summarizes related records, for example by adding a numeric column from selected order lines.

| Line | Packs ordered | Units per pack | Ordered units | Shipped units |
|---|---:|---:|---:|---:|
| A | 3 | 40 | 120 | 120 |
| B | 2 | 40 | 80 | 80 |
| Total | | | 200 | 200 |

## Follow the two calculations

1. Read across line A. The expression `PackCount * UnitsPerPack` gives 120. Use the column names from your own table.
2. Read down Shipped units. The Order is the parent record. Each Order Line points back to it. A rollup sums the stored numeric Shipped units values on qualifying lines.
3. After saving B, the displayed total may still be 120. **Asynchronous** means the calculation can finish after the original save. Inspect the last calculation time, relationship and filters before changing the expression.

## Try a partial delivery

Line B ordered two packs, but only one has shipped. Change its shipped quantity to 40. Keep the ordered quantity at two packs.

**Expected result.** Ordered units stay at 200. When recalculated, shipped units become 160. The remaining 40 are outstanding. If a dispatch decision requires a current total, verify the source lines or run a check that finishes before the dispatch is approved. A delayed summary can be accurate for an earlier moment and still mislead a dispatcher.

## Replay the animation

At SUM children, decide whether the number shown is ordered units or shipped units.

Watch for **Edit row** → **120 units**  
Compare with **SUM children** → **Refresh**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/define-rollup-fields)

---

[← 07](07-currency-and-datetime.md) · [All 18 lessons](../README.md) · [09 →](09-db-relationships-1to1.md)
