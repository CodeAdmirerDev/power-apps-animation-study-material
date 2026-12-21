# 07 · Currency & Date/Time behaviors

[← 06](06-choices-and-autonumber.md) · [All 18 lessons](../README.md) · [08 →](08-formula-calculated-rollup.md)

Asha’s birthday is 15 August. A colleague overseas opens the app and sees 14 August. The app has treated a calendar date as an instant on a clock.

## Trace the conversion

**UTC** is a shared time reference. An offset tells you how far a local clock is ahead of or behind it. The animation starts at midnight in India.

| Clock | Calculation | Result |
|---|---|---|
| India, UTC+05:30 | Start | 15 Aug 1995, 00:00 |
| UTC | Subtract 5 hours 30 minutes | 14 Aug, 18:30 |
| Viewer at UTC−07:00 | Subtract 7 more hours | 14 Aug, 11:30 |

Each row describes the same instant. That is useful for meetings. It changes what the colleague sees for a birthday.

## Pick a behavior before a format

- **User Local** converts an instant for the viewer. Use it for a meeting that everyone attends simultaneously.
- **Date Only** preserves a calendar date. Use it for the birthday.
- **Time Zone Independent** preserves a clock reading across viewers. Consider it for a posted local opening time that should always read 09:00.

A display format can hide the time while the underlying conversion continues. Test with two time zones and a value close to midnight.

## Money also needs context

**Transaction currency** is the currency of the sale. **Base currency** is a shared currency used for comparison. A money column can have a corresponding base value calculated using the applicable exchange rate.

**Try it.** One order is €100 and another is $100. Assume €1 converts to $1.10 and the base is USD.

**Expected result.** The base amounts are $110 and $100, totaling $210. Adding the two raw numbers loses their units. Check the stored rate and rounding when comparing with a report.

## Replay the animation

Pause at Save IST. Work out the date the second viewer will see before continuing.

Watch for **Save IST** → **Off by 1 day**  
Compare with **Date Only** → **2x Currency**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/behavior-format-date-time-field)

---

[← 06](06-choices-and-autonumber.md) · [All 18 lessons](../README.md) · [08 →](08-formula-calculated-rollup.md)
