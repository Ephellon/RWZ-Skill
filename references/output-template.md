[output-template.md](https://github.com/user-attachments/files/35540606/output-template.md)
# Human-Readable Output Template

Use this format for every rule. Keep the sections in this order.

```markdown
## 01 — Rule Name

**Status: ENABLED**

### Plain-language description

Move messages from the Example Operations mailbox to the Operations folder.

### Conditions

- The sender is **[Example Operations](mailto:operations@example.org)**.
- The subject contains `Daily Report` or `Shift Report`.

### Actions

- Assign the **Operations** category.
- Move the message to the **Operations** folder.

### Exceptions

None.

### Processing behavior

CONTINUE processing subsequent rules.

> Later rules **may** recategorize or move the message.

### Audit note

The phrase `Report` would be broader than the two stored phrases; preserve the exact stored terms.
```

## Required wording

Status:

```text
Status: ENABLED
Status: DISABLED
```

No exceptions:

```text
None.
```

Processing:

```text
CONTINUE processing subsequent rules.
STOP processing subsequent rules.
```

Footer for continuing rules:

```markdown
> Later rules **may** recategorize or move the message.
```

## Address formatting

When an explicit SMTP address is available:

```markdown
[Example Operations](mailto:operations@example.org)
```

When only the address is useful:

```markdown
[`notifications@example.org`](mailto:notifications@example.org)
```

When SMTP is not exposed:

```markdown
**Example Operations** — Exchange identity present; SMTP address not exposed.
```

Do not put an Exchange distinguished name in a `mailto:` link.

## Report introduction template

```markdown
# Outlook Rules — Human-Readable Breakdown

This document reconstructs **NN rules** from the supplied Outlook RWZ data. Rules are presented in stored execution order.

## Reading the breakdown

- Alternatives inside one condition are **OR**.
- Separate condition bullets are **AND**.
- Stop processing applies only when the rule matches and no exception applies.
- Email addresses exposed by the RWZ data are linked with `mailto:`. Exchange-only identities without a visible SMTP address remain unlinked.
- Conclusions based on a text-rendered binary rather than original bytes are labeled accordingly.
```

## Source-limit template

```markdown
## Source and interpretation limits

The source was [an original RWZ / reconstructed Base64 / a hex dump / a text-rendered binary]. [State which offsets, fields, or behaviors were confirmed.] Readable strings alone do not prove element boundaries. Unknown fields and opaque entry identifiers were preserved or omitted from the plain-language summary without assigning unsupported meanings.
```
