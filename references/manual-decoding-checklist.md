[manual-decoding-checklist.md](https://github.com/user-attachments/files/35540611/manual-decoding-checklist.md)
# Manual Decoding Checklist

Use one copy of this checklist per file and one rule worksheet per rule.

## File worksheet

- [ ] Preserve the original file.
- [ ] Record filename: ______________________________
- [ ] Record byte length: ___________________________
- [ ] Record SHA-256: _______________________________
- [ ] Input type: original / Base64 / hex / pasted text
- [ ] Confirm little-endian with a known count or size.
- [ ] Confirm UTF-16LE with a known rule name.
- [ ] Decode version stamp.
- [ ] Decode writer version.
- [ ] Record extra-data length.
- [ ] Record declared rule count: ___________________
- [ ] Record first rule offset: _____________________
- [ ] Record footer offset after final rule: ________

## Rule worksheet

### Identity

- Rule number: _____________________________________
- Start offset: ____________________________________
- Declared size or end offset: ______________________
- Rule version: ____________________________________
- Name: ____________________________________________
- Status: ENABLED / DISABLED / UNKNOWN
- Server/client indicators: ________________________
- Other flags preserved as hex: ____________________
- Declared element count: __________________________

### Element worksheet

Repeat for every element:

- Element number: __________________________________
- Start offset: ____________________________________
- Class tag/name: __________________________________
- Schema/version: __________________________________
- Identifier: ______________________________________
- Parameter count: _________________________________
- Flags/reserved bytes: ____________________________
- Typed payloads: __________________________________
- Meaning from specification: ______________________
- Condition / action / exception / control / unknown
- End offset: ______________________________________
- Confidence: confirmed / high / probable / unknown

### Boundary checks

- [ ] Decoded element count equals declared count.
- [ ] Cursor lands on the declared rule-data boundary.
- [ ] Next bytes form a plausible next rule or footer.
- [ ] Unknown bytes were preserved, not skipped.

### Logic worksheet

Conditions:

1. __________________________________________________
2. __________________________________________________
3. __________________________________________________

Actions:

1. __________________________________________________
2. __________________________________________________
3. __________________________________________________

Exceptions:

1. __________________________________________________
2. __________________________________________________

Processing:

- [ ] CONTINUE processing subsequent rules.
- [ ] STOP processing subsequent rules.
- [ ] Unknown; needs confirmation.

### Objects and references

Folders:

- ___________________________________________________

Categories:

- ___________________________________________________

Recipients and addresses:

- Display name: _____________________________________
- Address type: _____________________________________
- SMTP: _____________________________________________
- Exchange/X500: ____________________________________
- Entry ID present: yes / no
- Safe to create `mailto:` link: yes / no

### Audit questions

- [ ] Does the rule name match its actual behavior?
- [ ] Are substring conditions too broad?
- [ ] Are separate condition types correctly treated as AND?
- [ ] Are list entries correctly treated as OR?
- [ ] Does a category set have unexpected all-categories behavior?
- [ ] Does the destination match the advertised folder?
- [ ] Can a previous STOP rule prevent this rule?
- [ ] Can a later rule undo or change this rule?
- [ ] Is an external forward present?
- [ ] Are any recipients stale or organizationally inconsistent?
- [ ] Does the rule depend on Outlook running locally?
- [ ] Is a live test needed?

Audit note:

_____________________________________________________
_____________________________________________________
