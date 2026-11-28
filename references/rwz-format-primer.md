# RWZ Format Primer

## 1. What an RWZ file is

Classic Outlook can export message rules into a binary file with the `.rwz` extension. It is not a text file, even though many names, folders, categories, and addresses are stored as readable Unicode strings inside it.

Microsoft's user documentation says RWZ import and export belongs to classic Outlook. The file is primarily an Outlook interchange and backup format, not a general-purpose public text format.

## 2. The mental model

Think of the file as nested boxes:

```text
File
├── Header
├── Rule count
├── Rule
│   ├── Rule header
│   ├── Element count
│   └── Elements
│       ├── Element identifier
│       ├── Flags and parameter count
│       └── Typed values
├── Rule
│   └── ...
└── Footer
```

The readable words are payloads inside those boxes. The counts and lengths tell you which box each word belongs to.

## 3. Endianness

RWZ numeric fields are little-endian.

Little-endian means the least-significant byte appears first.

```text
Bytes          Little-endian value
01 00          1
02 00          2
36 00 00 00    54
90 01 00 00    0x00000190
00 00 14 00    0x00140000
```

A quick manual method:

1. Reverse the byte order for the displayed integer.
2. Read the resulting hexadecimal number.
3. Do not reverse individual bits.

Example:

```text
36 00 00 00
-> 00 00 00 36
-> hexadecimal 0x36
-> decimal 54
```

## 4. UTF-16LE strings

Many RWZ strings use UTF-16 little-endian. Basic Latin characters therefore appear as the character byte followed by `00`.

```text
54 00 65 00 61 00 6D 00 73 00
 T     e     a     m     s
```

A null-terminated version ends with `00 00`.

Do not remove every `00` byte globally. Binary fields and non-ASCII characters also contain zeros. Decode only the byte range belonging to the string.

## 5. GUIDs are not reversed as a whole

Windows GUID packet representation is field-based:

```text
Data1: 4 bytes, little-endian
Data2: 2 bytes, little-endian
Data3: 2 bytes, little-endian
Data4: 8 bytes, packet order
```

For bytes:

```text
78 56 34 12  BC 9A  F0 DE  11 22 33 44 55 66 77 88
```

the displayed GUID is:

```text
12345678-9ABC-DEF0-1122-334455667788
```

## 6. A simplified header example

The following illustrates the style of an Outlook 2016-or-later stream. Exact fields vary by version, so use the referenced specification.

```text
00 00 14 00                         VersionStamp = 0x00140000
00 00 14 06                         WriterVersion
00 00 00 00 ×3                      Reserved or unknown fields
00 00 00 00                         ClearCategoriesRuleCreated
00 00 00 00 00 00 00 00            Server-related flags
01 00 00 00                         PromptToConvertInboxAssistantRules
01 00 00 00                         ConvertInboxAssistantRules
00 00 00 00                         ExtraDataSize = 0
01 00                               NumberOfRules = 1
```

The important lesson is not to memorize every field. It is to:

- read the correct width;
- use little-endian;
- advance the cursor exactly;
- verify the rule count and boundaries.

## 7. A simplified rule example

```text
00 00 14 00                       Rule version
08 52 00 55 00 ... 45 00         Length-prefixed Unicode name
01 00 00 00                       Enabled
00 00 00 00 ×4                   Additional rule flags/identifiers
36 00 00 00                       Element data size = 54
02 00                             Number of elements = 2
```

The exact meaning of the four fields after `Enabled` depends on the version and specification. Do not relabel them from memory.

## 8. Rule elements

An element tells Outlook one piece of rule behavior. Examples include:

- after a message arrives;
- subject contains text;
- body contains text;
- sender is a recipient;
- message has an attachment;
- assign a category;
- move or copy to a folder;
- forward to recipients;
- mark read;
- set importance;
- display an alert;
- play a sound;
- stop processing more rules;
- exception variants of conditions.

A new-class element can begin with a marker and class name such as `CRuleElement`, followed by an identifier, parameter count, flags, and typed parameters. Later elements may use a compact class tag instead of repeating the class name.

Always use the specification's element table for the file version. A familiar payload does not override the identifier.

## 9. MAPI property data inside elements

Some elements embed MAPI-style property arrays. A property tag combines:

- a property identifier; and
- a property type.

The type determines how many bytes to read and how to decode them. Common types include 16-bit and 32-bit integers, strings, binary blobs, time values, GUIDs, and multivalue arrays.

Use Microsoft MS-OXCDATA for the property data types and exact count rules.

## 10. Recipient records

One person or mailbox can appear in several forms at once:

```text
Display name:       Example Operations Mailbox
Address type:       EX
Exchange identity:  /o=Example/ou=Administrative Group/cn=Recipients/cn=...
SMTP address:       example.operations@example.org
Entry ID:           opaque binary bytes
```

The Exchange identity is not an SMTP address. If SMTP is absent, leave the recipient unlinked.

A display name may also contain a duty title, rank, section, or old organizational label. Preserve it as stored and note conflicts rather than silently correcting it.

## 11. Logic reconstruction

A list of phrases inside one condition is usually an OR list:

```text
subject contains "training" OR "certificate" OR "CBT"
```

Different condition elements are normally ANDed:

```text
sender is Example Mailbox
AND subject contains "NOTAM"
AND message is sent to All Personnel
```

Exceptions are evaluated after the positive conditions. If an exception matches, the rule's actions do not run.

## 12. Rule order

Rule order is executable logic, not presentation.

```text
Rule 1 matches and says STOP -> Rule 2 never runs.
Rule 1 matches and says CONTINUE -> Rule 2 may also act.
```

A later rule may change a category, move a message again, or mark it read. Document that possibility whenever processing continues.

## 13. Why pasted binary looks chaotic

When raw RWZ bytes are pasted into a text box:

- control bytes become blank or unusual characters;
- UTF-16LE appears as widely spaced letters;
- null bytes may disappear;
- the application may replace invalid characters;
- line wrapping invents visual boundaries that do not exist in the file.

Readable strings remain useful clues, but they are not a substitute for offsets, counts, lengths, and identifiers.
