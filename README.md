# Outlook RWZ Audit Skill

This package is a portable, agent-agnostic skill for reading classic Microsoft Outlook `.rwz` rule exports and turning them into a human-readable rule inventory and audit.

It is deliberately written in plain English. A person can follow it with a hex editor and a calculator, or use it as the specification for a small parser. It does not depend on a particular AI product, programming language, or automation framework.

## What is in this package

- `SKILL.md` — the main procedure.
- `references/rwz-format-primer.md` — the binary-format concepts needed to read an RWZ file.
- `references/manual-decoding-checklist.md` — a printable, rule-by-rule worksheet.
- `references/output-template.md` — the required human-readable output format.
- `references/implementation-pseudocode.md` — a language-neutral parser skeleton.
- `references/source-links.md` — primary and supporting documentation.
- `examples/annotated-bytes.md` — small byte-level examples.
- `examples/rule-writeups.md` — examples of good human-readable rule documentation.

## Recommended use

1. Read `SKILL.md` once from top to bottom.
2. Keep `references/rwz-format-primer.md` open while examining the file.
3. Use `references/manual-decoding-checklist.md` for each rule.
4. Write the final report with `references/output-template.md`.
5. Check uncertain fields against the links in `references/source-links.md`.

## Scope

This skill is for **read-only analysis and documentation**. It does not teach direct binary modification of RWZ files. Rewriting an RWZ without complete format coverage can corrupt the rule set or silently change behavior. Make rule changes in classic Outlook unless a tested writer preserves every structure it does not understand.
