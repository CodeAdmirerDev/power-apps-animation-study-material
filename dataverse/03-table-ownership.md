# 03 · Table ownership: User/Team vs. Organization

[← 02](02-table-types.md) · [All 18 lessons](../README.md) · [04 →](04-keys-and-primary-name.md)

Two agents use the same support app. Both need the list of regions, but each should see only their own tickets. The difference starts with **ownership**, the way Dataverse associates records with a person, team or organization.

**Privilege** means permission to perform an operation such as Read. **Access depth** describes which rows that privilege can cover. **Sharing** can give someone access to a particular row beyond the rows they usually see.

## Compare two designs

| Table | Ownership | What to configure |
|---|---|---|
| Ticket | User or team | Assign a responsible owner and give agents an appropriate Read depth |
| Region | Organization | Give readers table-wide Read and reserve changes for maintainers |

A team can own a ticket when work belongs to a queue of people. An organization-owned region has no individual owner to reassign. Organization ownership still requires table privileges.

## Walk through a handover

1. Create fictional ticket T1 owned by Asha and T2 owned by Ravi on paper.
2. Assume each agent has only user-level Read, with no team grants, hierarchy access or shares. Asha sees T1 and Ravi sees T2.
3. Transfer T1 to Ravi. Assuming the previous owner retains no share, Ravi can now see both. The ticket number stays T1.
4. Grant Asha a read share on T1. She can see it again even though Ravi still owns it.

## Test your design

Should you create an Owner column containing an agent’s name on an organization-owned Ticket table?

**Expected answer.** A text label can record an assignment, but it cannot provide owner-based access. Choose the ownership model when designing the table. If someone sees unexpected rows, inspect team memberships, shares and additional roles before changing the form.

## Replay the animation

At Row filter, predict what changes when a ticket moves to another owner.

Watch for **Owner col** → **Row filter**  
Compare with **No Owner** → **All or none**

[Further reading on Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/admin/wp-security-cds)

---

[← 02](02-table-types.md) · [All 18 lessons](../README.md) · [04 →](04-keys-and-primary-name.md)
