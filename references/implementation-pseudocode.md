# Language-Neutral Implementation Pseudocode

This is a design sketch, not a replacement for the version-specific RWZ specification.

## 1. Reader primitives

Build a reader that owns an immutable byte array and a cursor.

```text
Reader
  bytes
  position

  remaining()
  tell()
  seek(offset)
  read_bytes(count)
  read_u8()
  read_u16_le()
  read_u32_le()
  read_u64_le()
  read_guid_windows()
  read_utf16le(character_count)
  read_utf16le_bytes(byte_count)
  subreader(byte_count)
```

Every read must check that enough bytes remain. A failed bounds check is an error, not an empty value.

Example little-endian primitive:

```text
function read_u32_le():
    b0 = read_u8()
    b1 = read_u8()
    b2 = read_u8()
    b3 = read_u8()
    return b0 + (b1 << 8) + (b2 << 16) + (b3 << 24)
```

## 2. Windows GUID primitive

```text
function read_guid_windows():
    data1 = read_u32_le()
    data2 = read_u16_le()
    data3 = read_u16_le()
    data4 = read_bytes(8)
    return format_guid(data1, data2, data3, data4)
```

Do not call `reverse(read_bytes(16))`.

## 3. Bounded parsing

Whenever the format gives a size, create a bounded child reader.

```text
rule_data_size = reader.read_u32_le()
rule_data = reader.subreader(rule_data_size)
parse_rule_elements(rule_data)
assert rule_data.remaining() == 0
```

This prevents a malformed or misunderstood rule from consuming the next rule.

## 4. Data model

Keep the parsed representation separate from the final prose.

```text
RulesFile
  header
  rules[]
  footer
  warnings[]

Rule
  index
  start_offset
  end_offset
  name
  enabled
  flags
  declared_element_count
  elements[]
  conditions[]
  actions[]
  exceptions[]
  processing_behavior
  recipients[]
  folders[]
  categories[]
  warnings[]

RuleElement
  start_offset
  end_offset
  class_tag
  schema
  identifier
  parameter_count
  flags
  parameters[]
  semantic_kind
  semantic_name
  confidence
```

Store raw bytes or raw hexadecimal for every unknown field.

## 5. File parser skeleton

```text
function parse_rwz(bytes):
    reader = Reader(bytes)
    file = RulesFile()

    file.header = parse_header(reader)
    rule_count = file.header.rule_count

    for index from 1 through rule_count:
        file.rules.append(parse_rule(reader, index, file.header.version))

    file.footer = parse_footer(reader, file.header.version)

    if reader.remaining() != 0:
        file.warnings.append("Unparsed trailing bytes")

    return file
```

Use the format specification to define `parse_header` and `parse_footer` for each version.

## 6. Rule parser skeleton

```text
function parse_rule(reader, index, version):
    rule = Rule(index=index, start_offset=reader.tell())

    rule.version = read_rule_version(reader, version)
    rule.name = read_rule_name(reader, version)
    rule.enabled = read_enabled(reader, version)
    rule.flags = read_rule_header_flags(reader, version)

    data_size = reader.read_u32_le()
    element_count = reader.read_u16_le()
    data = reader.subreader(data_size)

    for element_index from 1 through element_count:
        rule.elements.append(parse_element(data, version))

    if data.remaining() != 0:
        error("Rule element data did not end on its declared boundary")

    classify_elements(rule)
    reconstruct_logic(rule)
    rule.end_offset = reader.tell()
    return rule
```

The field order above is illustrative. Use the exact version-specific order from the specification.

## 7. Element dispatch

```text
function parse_element(reader, version):
    start = reader.tell()
    class_information = read_class_tag_or_new_class(reader, version)
    identifier = reader.read_u32_le()
    parameter_count = reader.read_u32_le()
    flags = read_element_flags(reader, version)

    decoder = lookup_decoder(version, class_information, identifier)

    if decoder exists:
        parameters = decoder.read_parameters(reader, parameter_count)
        confidence = "confirmed"
    else:
        parameters = preserve_unknown_element(reader, parameter_count)
        confidence = "unknown"

    return RuleElement(
        start_offset=start,
        end_offset=reader.tell(),
        identifier=identifier,
        parameters=parameters,
        confidence=confidence
    )
```

Unknown-element preservation is difficult when the element does not contain a self-describing size. If you cannot determine the boundary safely, stop parsing that rule and report the exact offset. Do not scan forward for the next readable rule name.

## 8. Semantic reconstruction

Keep binary decoding and Outlook logic as separate passes.

```text
function classify_elements(rule):
    for element in rule.elements:
        mapping = element_table[element.identifier]
        element.semantic_kind = mapping.kind
        element.semantic_name = mapping.name

function reconstruct_logic(rule):
    rule.conditions = elements where kind == CONDITION
    rule.actions = elements where kind == ACTION
    rule.exceptions = elements where kind == EXCEPTION
    rule.processing_behavior = STOP if a stop-processing element exists else CONTINUE
```

A list inside one element stays one list. Separate elements stay separate bullets.

## 9. Address extraction

```text
function describe_recipient(recipient):
    if recipient.smtp_address is explicit:
        return markdown_mailto(recipient.display_name, recipient.smtp_address)
    else if recipient.exchange_dn exists:
        return recipient.display_name + " — Exchange identity present; SMTP address not exposed."
    else:
        return recipient.display_name
```

Validate the SMTP syntax conservatively, but do not “correct” unusual addresses. Preserve the exact stored spelling and add a note.

## 10. Report generation

Generate the prose only after the full file has parsed and boundary checks have passed.

```text
for rule in rules_file.rules:
    emit heading(rule.index, rule.name)
    emit status(rule.enabled)
    emit plain_language_summary(rule)
    emit conditions(rule.conditions)
    emit actions(rule.actions)
    emit exceptions(rule.exceptions or "None.")
    emit processing(rule.processing_behavior)
    if processing == CONTINUE:
        emit "Later rules may recategorize or move the message."
    emit audit_notes(rule.warnings)
```

Do not let the prose generator infer a condition from a folder name or infer an address from a display name.

## 11. Tests to write first

Before parsing a real mailbox export, test:

1. `01 00` reads as 1.
2. `36 00 00 00` reads as 54.
3. UTF-16LE `54 00 65 00 73 00 74 00` reads as `Test`.
4. A Windows GUID is displayed with only its first three fields byte-swapped.
5. A child reader cannot read beyond its declared boundary.
6. A rule with two text phrases keeps them as one OR list.
7. Two different condition elements become two AND bullets.
8. An Exchange-only recipient does not receive a fabricated `mailto:` link.
9. An explicit SMTP address does receive a `mailto:` link.
10. A stop-processing element changes the report from CONTINUE to STOP.
