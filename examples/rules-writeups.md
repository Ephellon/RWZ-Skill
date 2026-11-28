[rules-writeups.md](https://github.com/user-attachments/files/35540625/rules-writeups.md)
# Example Human-Readable Rule Writeups

All names and addresses in these examples are fictional.

## Example 1 — Simple move rule that continues

```markdown
## 01 — Collaboration Links

**Status: ENABLED**

### Plain-language description

Move messages containing the collaboration-service domain to the Collaboration folder.

### Conditions

- The message body contains `collab.example.org`.

### Actions

- Move the message to the **Collaboration** folder.

### Exceptions

None.

### Processing behavior

CONTINUE processing subsequent rules.

> Later rules **may** recategorize or move the message.

### Audit note

This can also match forwarded or quoted messages containing an old collaboration link.
```

## Example 2 — Exact sender with SMTP link

```markdown
## 02 — Automated Reports

**Status: ENABLED**

### Plain-language description

Move reports from the automated reporting mailbox to the Reports folder.

### Conditions

- The sender is **[Automated Reports](mailto:reports@example.org)**.

### Actions

- Move the message to the **Reports** folder.

### Exceptions

None.

### Processing behavior

STOP processing subsequent rules.
```

## Example 3 — Multiple conditions and exceptions

```markdown
## 03 — All-Hands Notices

**Status: ENABLED**

### Plain-language description

Move routine all-hands notices from the command mailbox to Minor Updates, except important or directly addressed messages.

### Conditions

- The sender is **Command Information** — Exchange identity present; SMTP address not exposed.
- The message is sent to **All Personnel**.
- The subject contains `NOTICE:` or `INFORMATION:`.

### Actions

- Move the message to the **Minor Updates** folder.
- Mark the message as read.

### Exceptions

- Except if your name is in the To or Cc box.
- Except if marked **High Importance**.

### Processing behavior

STOP processing subsequent rules.
```

The three separate condition bullets are ANDed. The two phrases inside the subject condition are alternatives.

## Example 4 — Disabled category-cleanup rule

```markdown
## 04 — Category Cleaner

**Status: DISABLED**

### Plain-language description

When enabled, clear the Working category after completion unless the stored category-set exception matches.

### Conditions

- The message is assigned the **Working** category.

### Actions

- Clear the message's categories.

### Exceptions

- Except if the message is simultaneously assigned **Calendar**, **Done**, and **Reference**.

### Processing behavior

CONTINUE processing subsequent rules.

> Later rules **may** recategorize or move the message.

### Audit note

The category selector stores one set rather than three independent OR exceptions. A live Outlook test showed that all selected categories were required, so the rule remains disabled.
```

## Example 5 — Same-named rules that are not duplicates

```markdown
## 05 — Daily Report (Section S)

**Status: ENABLED**

### Plain-language description

Forward attached daily reports to the temporary-position section recipient and file them in Daily Reports.

### Conditions

- The subject contains `Daily Report`.
- The message has an attachment.

### Actions

- Forward the message to **Section S Recipient** — Exchange identity present; SMTP address not exposed.
- Move the message to the **Daily Reports** folder.

### Exceptions

None.

### Processing behavior

STOP processing subsequent rules.
```

```markdown
## 06 — Daily Report (Section T)

**Status: ENABLED**

### Plain-language description

Forward attached daily reports to the standard section recipient and file them in Daily Reports.

### Conditions

- The subject contains `Daily Report`.
- The message has an attachment.

### Actions

- Forward the message to **Section T Recipient** — Exchange identity present; SMTP address not exposed.
- Move the message to the **Daily Reports** folder.

### Exceptions

None.

### Processing behavior

STOP processing subsequent rules.

### Audit note

This rule is not a duplicate of the Section S rule; the one-character section designation is operationally meaningful.
```

## Example 6 — External forwarding

```markdown
## 07 — Travel Itinerary Forward

**Status: ENABLED**

### Plain-language description

Forward itinerary messages from the travel service to the configured external mailbox.

### Conditions

- The sender is [`itinerary@example-travel.org`](mailto:itinerary@example-travel.org).

### Actions

- Forward the message to [`traveler@example.net`](mailto:traveler@example.net).

### Exceptions

None.

### Processing behavior

CONTINUE processing subsequent rules.

> Later rules **may** recategorize or move the message.

### Audit note

Validate automatic external forwarding against applicable access, handling, records, privacy, and release policies.
```
