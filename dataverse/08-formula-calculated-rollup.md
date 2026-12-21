# 08 · Formula (Power Fx) vs. Calculated vs. Rollup

[← 07](07-currency-and-datetime.md) · [All 18 lessons](../README.md) · [09 →](09-db-relationships-1to1.md)

A warehouse sells packs of 40 items. The clerk needs units per order line and the total units actually shipped. These sound alike until a shipment is only partly fulfilled.

## Identify the inputs

A **formula column** uses Power Fx, an expression language familiar to spreadsheet users. A **calculated column** uses a separate calculation designer. Both can express suitable row calculations, with different supported functions and data types. A **rollup** summarizes related records, for example by adding a numeric column from selected order lines.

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

**Expected result.** Ordered units stay at 200. When recalculated, shipped units become 160. The remaining 40 are outstanding. If a dispatch decision requires a current total, verify the source lines or use appropriate synchronous validation. A delayed summary can be accurate for an earlier moment and still mislead a dispatcher.

## Replay the animation

At SUM children, decide whether the number shown is ordered units or shipped units.

Watch for **Edit row** → **120 units**  
Compare with **SUM children** → **Refresh**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/define-rollup-fields)

---

[← 07](07-currency-and-datetime.md) · [All 18 lessons](../README.md) · [09 →](09-db-relationships-1to1.md)
