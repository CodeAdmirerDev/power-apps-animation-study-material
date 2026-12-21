# 14 · Business Rules: scopes, power & hard limits

[← 13](13-cascading-rules.md) · [All 18 lessons](../README.md) · [15 →](15-security-model.md)

A sales team allows discounts up to and including 50%. A seller enters 60% in a form. Later an integration sends the same value. Should the outcome depend on which screen was open?

A **business rule** combines a condition with an action. The **scope** decides where it runs. **Client-side** logic runs in the user interface. **Server-side** logic can enforce a requirement when a supported request reaches Dataverse.

## Turn a sentence into a test

Use a numeric Discount column where 50 means 50 percent. If your app stores fractions, the corresponding boundary is 0.50. Choose a convention before writing the condition.

| Submitted value | Expected decision | Reason |
|---|---|---|
| 49 | Accept | Below the limit |
| 50 | Accept | Exactly on the boundary |
| 51 | Reject | Above the limit |
| 60 | Reject | Above the limit |

## Choose the scope

1. Use a specific form rule to reveal an explanation field on a renewal form. A form-only rule cannot protect an independent API write.
2. For the shared limit, configure an Entity (table) scope rule. If Discount is greater than 50, show a validation error explaining the limit. Validate, activate and test the rule.
3. Try both create and update through the form and a supported API client in a test environment. Confirm a rejected update leaves the previous saved value intact.

## Try a harder requirement

The discount now depends on unpaid invoices on other rows. Could a rule that only checks Discount enforce it?

**Expected answer.** A same-row comparison cannot inspect that invoice history. Consider synchronous server logic such as a plug-in if the write must be blocked before completion. Form JavaScript can help users understand the issue. A later notification flow may arrive after the invalid value has already been saved.

## Replay the animation

At Entity Scope, predict the result of submitting 50 and then 51 through an integration.

Watch for **Form Scope** → **Entity Scope**  
Compare with **Same row** → **JS / Plugin**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/data-platform-create-business-rule)

---

[← 13](13-cascading-rules.md) · [All 18 lessons](../README.md) · [15 →](15-security-model.md)
