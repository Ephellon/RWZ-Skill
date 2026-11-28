# Documentation and Source Links

Use the most specific source available. The RWZ format is not fully documented by Microsoft as a standalone public specification, so the OutlookRulesReader project is the practical format reference; Microsoft Open Specifications are authoritative for embedded Microsoft property and GUID structures.

Source list prepared 28 November 2026. Repository paths can move; if a deep link fails, open the repository root and locate the same filename.

## Primary RWZ reference

### OutlookRulesReader repository

- Repository: https://github.com/hughbe/OutlookRulesReader
- Working Markdown specification: https://github.com/hughbe/OutlookRulesReader/blob/main/spec/Rules.md
- Working PDF specification: https://github.com/hughbe/OutlookRulesReader/blob/main/docs/RWZ%20Format.pdf

Recommended reading order:

1. Section 1 for the annotated byte breakdown and file mental model.
2. Sections 7–10 for rule elements and their payload structures.
3. Earlier structural sections whenever a count, size, version, or boundary is unclear.

Treat this project as a reverse-engineered working specification, not a Microsoft guarantee.

## Microsoft documentation

### Importing and exporting RWZ files

- Import or export a set of rules in classic Outlook: https://support.microsoft.com/en-us/office/import-or-export-a-set-of-rules-in-classic-outlook-f54b5bd2-40e0-426e-9f25-e51fa14eeb95

Use this for the supported user workflow and the limitation that RWZ import/export is a classic Outlook feature.

### Outlook rule semantics and object model

- Managing Rules in the Outlook Object Model: https://learn.microsoft.com/en-us/office/vba/outlook/how-to/rules/managing-rules-in-the-outlook-object-model
- Specifying Rule Conditions: https://learn.microsoft.com/en-us/office/vba/outlook/how-to/rules/specifying-rule-conditions
- Specifying Rule Actions: https://learn.microsoft.com/en-us/office/vba/outlook/how-to/rules/specifying-rule-actions
- Stop processing more rules in Outlook: https://support.microsoft.com/en-us/outlook/mail/stop-processing-more-rules-in-outlook

These sources explain Outlook-level concepts. The Outlook object model has only partial parity with the Rules Wizard, so absence from the object model does not prove absence from an RWZ.

### Embedded property data

- MS-OXCDATA overview, Property Data Types: https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oxcdata/0c77892e-288e-435a-9c49-be1c20c7afdb
- MS-OXCDATA, PropertyValue Structure: https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oxcdata/cbff4eb6-e8d7-47ee-9463-a2c5daee2ee7

Use these for property tags, value widths, multivalue counts, strings, binary values, times, and GUID-valued properties. MS-OXCDATA states that numeric property values are little-endian.

### GUID packet representation

- MS-DTYP, GUID Packet Representation: https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-dtyp/001eec5a-7f8b-4293-9e21-ca349392db40

Use this to decode GUID fields correctly: `Data1`, `Data2`, and `Data3` are little-endian; the final eight bytes remain in packet order.

### Rule-action structures used for comparison

- MS-OXORULE, ActionBlock Structure: https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oxorule/0c74ec4f-896d-425e-9e6d-20c531fe83ce
- MS-OXORULE overview: https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oxorule/

MS-OXORULE documents Exchange server rule structures and action semantics. It is useful for understanding embedded recipient and action concepts, but it is **not a substitute for the RWZ specification**. Do not assume byte-for-byte identity between an RWZ rule element and an MS-OXORULE structure.

## Optional implementation cross-check

- `rwzreader` TypeScript project: https://github.com/asklar/rwzreader

This independent implementation describes its low-level reader as handling little-endian integers and strings and can be useful as a second opinion. It is derivative of the OutlookRulesReader work and should not outrank the format specification or Microsoft Open Specifications.
