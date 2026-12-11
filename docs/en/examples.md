# Server naming examples for development and production

[AANS](../../README.md) · English · [Русский](../ru/examples.md) · [简体中文](../zh-CN/examples.md) · [日本語](../ja/examples.md)

An operations team has two VMs that serve the same course. One runs experiments and the other serves students. A message that mentions only “the teaching VM” is ambiguous. Start by adding a few columns to the existing inventory.

| Hostname | Environment | AANS label | Logical key |
| --- | --- | --- | --- |
| `course-dev-01` | `dev` | `caelis-sy-or-01` | `lab-caelis-01` |
| `course-prod-01` | `prod` | `caelis-sy-or-02` | `lab-caelis-02` |

## Can we keep our hostnames?

Yes. The native hostname stays in the first column. Use it with platform tools. The AANS label describes the service, and the logical key links records over time. In a ticket, include the source registry, environment and key, for example `campus1 / prod / lab-caelis-02`.

## Can both environments use 01?

Only if the scopes or series differ. Here both machines belong to `lab` and `caelis`, so they need different numbers. Changing the environment alone does not create a new logical key. Retain the platform UID to detect a replacement.

## How do we send the list to an AI assistant?

Copy the two packets separately. A packet has one scope, environment and type. Include the source separately. Keep the two functions in order.

```text
lab dev vm
caelis education compute 01
```

```text
lab prod vm
caelis education compute 02
```

A useful check is to ask which resource provides the course in production. The expected key is `lab-caelis-02`. A response containing only `02` loses the series and scope.

## When is a plain table enough?

For these two VMs, a table may be easier to read. Try grouping when roles repeat across a larger inventory. Compare the total prompt size with the table before adopting a new format.

[Compare token counts](comparison.md) · [Naming guide](people.md)
