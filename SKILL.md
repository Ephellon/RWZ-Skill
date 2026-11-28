---
name: outlook-rwz-audit
description: Read classic Outlook RWZ rule exports, reconstruct each rule in plain English, expose recoverable addresses and destinations, and audit ordering, overlaps, and stop-processing behavior without guessing.
version: 1.0
---

# Outlook RWZ Audit

## Purpose

Use this skill when someone provides a classic Microsoft Outlook `.rwz` file, a hexadecimal dump of one, a Base64 copy, or text produced by accidentally opening an RWZ as text.

The goal is to produce a dependable, human-readable description of every rule:

- rule name and enabled state;
- conditions;
- actions;
- exceptions;
- whether later rules continue;
- folders, categories, alerts, sounds, and recoverable email addresses;
- likely false positives, conflicts, stale recipients, or unexpected destinations.

Treat the task as **binary forensics plus business-logic review**. Do not infer meaning from nearby words alone when the element boundaries disagree.

## Core rules

1. **Work read-only.** Preserve the original RWZ and analyze a copy.
2. **Prefer original bytes.** An actual `.rwz` is better than Base64; Base64 is better than a hex dump; a pasted text rendering is the least reliable input.
3. **RWZ numeric fields are little-endian.** Read `01 00` as 1, not 256.
4. **Unicode strings are normally UTF-16LE.** Text may look like `D 2 3` or show a null byte after each character when viewed incorrectly.
5. **Windows GUIDs need field-aware decoding.** Do not reverse all 16 bytes as one number.
6. **Use lengths and counts as boundaries.** Never split rules only by searching for readable names.
7. **Separate facts from interpretations.** Label uncertain or opaque data instead of guessing.
8. **Preserve execution order.** Outlook evaluates rules in order, so order is part of the rule's meaning.
9. **Treat stop-processing as control flow.** A matching rule that stops processing prevents later rules from evaluating.
10. **Link only proven SMTP addresses.** If the bytes expose an address such as `person@example.org`, write `[person@example.org](mailto:person@example.org)`. Do not invent an SMTP address from a display name or Exchange distinguished name.

## Inputs and how to handle them

### Best: original `.rwz`

Keep the exact bytes. Record the file size and a SHA-256 hash before doing anything else.

### Acceptable: Base64 text

Decode it back to bytes before parsing. Confirm that decoding succeeds without discarded characters. Hash the reconstructed bytes.

### Acceptable: hexadecimal dump

Require two hexadecimal digits per byte. Remove only known separators such as spaces, line numbers, and address columns. Reject odd-length or non-hex data rather than silently repairing it.

### Last resort: binary pasted as text

Use it only for visible strings and broad element patterns. The copy-and-paste path may have replaced control bytes, changed encoding, normalized line endings, or removed nulls. State that offsets, sizes, identifiers, and flags are provisional unless confirmed from original bytes.

## Procedure

### Step 1 — Preserve and identify the source

Record:

- filename;
- byte length;
- SHA-256 hash;
- how the data was obtained: original, Base64, hex dump, or text rendering;
- Outlook generation if known;
- whether the user says the rules are current, exported, or historical.

Do not overwrite the original.

### Step 2 — Confirm byte order and text encoding

Use obvious values near the start of the file.

Example:

```text
00 00 14 00  -> 0x00140000 when read little-endian
01 00        -> 1
36 00 00 00  -> 54
```

For a Unicode string:

```text
44 00 32 00 33 00 00 00  -> "D23" in UTF-16LE
```

If those interpretations produce sensible values, continue with little-endian numeric reads and UTF-16LE string reads.

### Step 3 — Read the file header

Use the OutlookRulesReader format specification as the source of truth. The general shape is:

```text
RWZ file
├── version and writer information
├── global flags and unknown/reserved fields
├── optional extra data
├── number of rules
├── rule 1
├── rule 2
├── ...
└── footer, template information, timestamp, or reserved data
```

Capture known fields exactly. Preserve unknown fields as raw hexadecimal with their offset and size.

Do not require every reserved field to be understood before documenting the rules.

### Step 4 — Walk the rules by count, length, and offset

For each rule, record the starting offset. Read the rule header using the version-specific structure in the specification.

Common fields include:

- rule version stamp;
- rule name as a length-prefixed Unicode string;
- enabled state;
- error, server-rule, and other flags;
- server rule identifier;
- size of the rule's element data;
- number of elements.

Use the declared data size to calculate the expected end of the rule. After decoding the elements, verify that the cursor lands on that boundary. If it does not, stop and resolve the mismatch before reading the next rule.

### Step 5 — Decode every rule element

A rule is a list of typed elements. Elements represent conditions, actions, exceptions, control-flow behavior, and supporting data.

For each element, capture:

1. element start offset;
2. class tag or new-class marker;
3. schema/version when present;
4. element identifier;
5. parameter count;
6. reserved or flag fields;
7. each typed parameter and its length;
8. element end offset;
9. plain-English meaning, if known.

Consult Sections 7–10 of the OutlookRulesReader specification for the element tables and data structures. Use Section 1's annotated breakdown as the quick mental model.

If an identifier is unknown, write something like:

```text
Unknown element 0x02A7 at offset 0x00001C40, 2 parameters, 38 bytes preserved.
```

Do not discard it and do not borrow the meaning of a neighboring element.

### Step 6 — Decode typed payloads carefully

#### Integers

Read 16-, 32-, and 64-bit values little-endian unless the governing structure explicitly says otherwise.

#### Strings

Respect the string type and its declared length. Do not search for the next null byte if the format supplies a length. For UTF-16LE, lengths may count characters or bytes depending on the structure; follow the field definition.

#### GUIDs

A Windows GUID's `Data1`, `Data2`, and `Data3` fields are little-endian. The final eight bytes remain in packet order. Use a GUID-aware routine or decode the fields individually.

#### MAPI property values

Embedded recipient, folder, and rule payloads can use Microsoft property data types. Use MS-OXCDATA for property tags, value types, counts, strings, binary values, and GUIDs. Remember that a property tag combines a property identifier and a property type.

#### Recipients and addresses

A recipient record may contain several representations:

- display name;
- Exchange/X500 distinguished name beginning with `/o=` or `EX:/O=`;
- address type such as `EX` or `SMTP`;
- SMTP address;
- opaque entry identifier.

Report all useful visible forms, but create a `mailto:` link only when an SMTP address is explicit or unambiguously mapped inside the same recipient record.

Good:

```markdown
[Alex Example](mailto:alex.example@example.org)
```

Not good:

```markdown
[Alex Example](mailto:alex.example@example.org)  <!-- guessed from the name -->
```

If only an Exchange identity is available, write:

```text
Alex Example — Exchange identity present; SMTP address not exposed.
```

#### Folders

A move or copy action may include an opaque entry ID plus a readable folder name. Report the readable name. Do not claim that the folder still exists merely because its stored name is visible.

### Step 7 — Reconstruct the logic

Group decoded elements into:

- trigger or rule type;
- conditions;
- actions;
- exceptions;
- processing behavior.

Use these logic conventions unless the element specification says otherwise:

- alternatives inside one text or recipient list are normally **OR**;
- separate enabled condition types are normally **AND**;
- exceptions suppress the rule when the exception evaluates true;
- stop-processing applies only after the rule matches and its exceptions do not.

Do not flatten all visible strings into one OR list.

#### Category warning

Multiple categories selected within one Outlook category condition or exception can be stored as one category set. In observed classic Outlook behavior, that set required all selected categories simultaneously rather than offering the intended “any one category” behavior. Document the stored set and recommend a live test. Do not rewrite it as OR merely because that sounds more useful.

### Step 8 — Determine rule order and control flow

Number rules in stored execution order.

For each rule, state exactly one of:

```text
CONTINUE processing subsequent rules.
```

or:

```text
STOP processing subsequent rules.
```

If processing continues, add this concise warning:

> Later rules **may** recategorize or move the message.

Audit especially for:

- two rules with the same trigger where the first stops processing;
- category-only rules followed by move rules;
- broad substring rules near the top;
- delete or junk rules before exceptions or alerts;
- a move action whose folder name does not match the rule name;
- client-only actions such as sounds, desktop alerts, or scripts;
- forwarding to external or personal addresses;
- renamed rules whose embedded recipient metadata still reflects an older role or section.

Do not collapse apparent duplicates until the full recipient and destination data have been compared. One-character organizational differences may be deliberate.

### Step 9 — Write the human-readable breakdown

Use the exact section order in `references/output-template.md`:

1. Rule number and name
2. Status in capitals
3. Plain-language description
4. Conditions
5. Actions
6. Exceptions
7. Processing behavior
8. Optional address note or audit note

Use `None.` when there are no exceptions.

Keep the plain-language description short and operational: what mail is selected, what Outlook does to it, and where it goes.

### Step 10 — Audit the advertised behavior

For each rule, ask:

- Do the conditions actually select what the name advertises?
- Are substring matches too broad?
- Is the destination folder correct?
- Are category, flag, importance, and read-state actions consistent?
- Does an exception unintentionally allow later rules to act?
- Does stop-processing prevent another required rule?
- Are recipient objects stale, duplicated, or role-based?
- Does the rule depend on classic Outlook being open?
- Does the rule expose or forward information outside the intended environment?

Write findings as concise audit notes, not accusations.

### Step 11 — Validate the report

Before delivery, verify:

- the documented rule count equals the header count;
- every rule has a unique sequence number;
- every rule has Status, Plain-language description, Conditions, Actions, Exceptions, and Processing behavior;
- all enabled/disabled states match the file;
- rules remain in stored order;
- every stop/continue statement matches the decoded element;
- all folder and category names preserve spelling and capitalization;
- every `mailto:` target is visibly supported by the bytes;
- unknown fields remain identified as unknown;
- no warning is stated as fact unless supported by the file or a live Outlook test.

## Confidence language

Use these labels when useful:

- **Confirmed** — directly supported by a decoded field and boundary.
- **High confidence** — supported by a known element and readable payload, but the input is not byte-faithful.
- **Probable** — structure is partially damaged or version-specific.
- **Unknown** — insufficient information; preserve raw bytes and do not guess.

## What not to do

- Do not decode the entire file as one text encoding.
- Do not identify rule boundaries by rule names alone.
- Do not assume all readable email-like text belongs to the nearest visible rule name.
- Do not convert an Exchange distinguished name into a guessed SMTP address.
- Do not assume two same-named rules are duplicates.
- Do not assume a visible folder name proves the folder is reachable.
- Do not modify offsets or lengths by hand and import the result into Outlook.
- Do not claim that a pasted text rendering is a byte-perfect RWZ.

## Completion standard

The work is complete when a reviewer can read the report from top to bottom and answer:

1. What does each rule select?
2. What does each rule do?
3. What prevents it from running?
4. Does processing continue?
5. Which rules can interfere with one another?
6. Which email addresses and folders are explicitly stored?
7. Which conclusions are uncertain and why?
