# Annotated Byte Examples

These examples teach the method. They are not a complete RWZ grammar.

## Example 1 — Little-endian integers

```text
Raw bytes:  01 00
Reverse:    00 01
Value:      1
Meaning:    A plausible count of one rule or one item
```

```text
Raw bytes:  36 00 00 00
Reverse:    00 00 00 36
Hex value:  0x36
Decimal:    54
Meaning:    A plausible 54-byte data size
```

If the same bytes were read as big-endian, they would produce 905,969,664, which is implausible for a small rule block.

## Example 2 — UTF-16LE rule name

```text
05 54 00 65 00 61 00 6D 00 73 00
```

A version-specific length prefix indicates five characters, followed by:

```text
54 00 = T
65 00 = e
61 00 = a
6D 00 = m
73 00 = s
```

Result:

```text
Teams
```

The length prefix's exact width and meaning must come from the version-specific string definition.

## Example 3 — Element identifier

```text
90 01 00 00
```

Read as a 32-bit little-endian integer:

```text
0x00000190
```

Do not read it as `0x90010000`.

The identifier tells you which element decoder to use. Look it up in the RWZ specification before assigning a plain-English label.

## Example 4 — GUID

```text
78 56 34 12 BC 9A F0 DE 11 22 33 44 55 66 77 88
```

Field-by-field:

```text
Data1: 78 56 34 12 -> 12345678
Data2: BC 9A       -> 9ABC
Data3: F0 DE       -> DEF0
Data4: 11 22 33 44 55 66 77 88
```

Displayed GUID:

```text
12345678-9ABC-DEF0-1122-334455667788
```

## Example 5 — Recovering an SMTP address

Suppose a recipient payload contains these visible fields within the same bounded record:

```text
Display name: Example Notifications
Address type: SMTP
Address:      notices@example.org
```

Human-readable output:

```markdown
The sender is **[Example Notifications](mailto:notices@example.org)**.
```

Suppose it contains only:

```text
Display name: Example Notifications
Address type: EX
Address:      /o=Example/ou=Administrative Group/cn=Recipients/cn=ABC123
```

Human-readable output:

```markdown
The sender is **Example Notifications** — Exchange identity present; SMTP address not exposed.
```

Do not manufacture `notices@example.org` from the display name.

## Example 6 — Why boundaries matter

A text rendering might show:

```text
Training Work Essentials Personal TODO
```

Without element boundaries, at least four interpretations are possible:

1. subject contains `Training`; assign `Work Essentials`; move to `Personal`; next rule is `TODO`;
2. subject contains `Training Work Essentials`; move to `Personal TODO`;
3. four phrases in one text list;
4. strings from two adjacent rules.

Lengths, identifiers, parameter counts, and rule-data sizes decide which interpretation is correct. Visual proximity does not.
