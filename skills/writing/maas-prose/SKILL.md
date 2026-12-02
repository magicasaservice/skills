---
name: maas-prose
description: >
  This skill should be used when prose is to be written in a named register
  or with deliberate attention to how the language works: its stance,
  sentence rhythm, devices, detail, and punctuation, on any subject.
  Trigger on requests to "write it deadpan", "make this drier", "write it
  in the X register", "a first-person essay", "a column", "match this
  voice", or to describe a new voice so it can be written again. Covers
  the rules every register shares, how to choose a register, the register
  references (currently deadpan), and how to add one.
metadata:
  version: "1.0.0"
---

# Prose

Language and how to use it. A register is a way of writing that can be
described in rules and counted: who is speaking, how the sentences run,
which devices recur, what is left out. This skill holds the rules all
registers share and one reference file per register. Nothing here depends
on the subject of a piece.

## Every register

- **Read the register’s reference in full before drafting**, and again
  before the final check. The cadence does not survive a skim.
- **One register per piece.** Never blend two.
- **True specifics.** When writing for or about a real person, get their
  facts first and ask when one is missing. Never invent them. In a test
  piece, list every invented detail afterwards so it can be replaced.
- **Count before finishing.** Each reference states its meter in numbers
  and ends with a checklist. Measure the draft against both; do not judge
  rhythm by feel.
- **Illustrations are never material.** The example sentences in the
  references are invented to show a device. Do not reuse one, in whole or
  in part.
- **House typography.** Typographic apostrophes and quotation marks
  (’ “ ”); British spelling; never the em dash. A register may be
  stricter than this, never looser.
- **No generated-prose tells.** The No AI-speak list in
  `maas-writing-style` applies to every register.

## Registers

| Register | Use when                                              | Reference               |
| -------- | ----------------------------------------------------- | ----------------------- |
| Deadpan  | One person speaks: calm, exact, funny by not reacting | `references/deadpan.md` |

When a request names no register, use the one whose “use when” fits. When
none fits, say so and ask, or fall back on `maas-writing-style`.

## Adding a register

A register is one file, `references/<name>.md`, with these sections in
this order: Stance, Rhythm, Moves, Devices, Detail, Mechanics, Before
calling it done. Add its row to the table above.

- **Language only.** Every rule must hold for any subject. Leave out the
  topic of whatever text the register was learnt from, its story, its
  layout, and any paragraph-by-paragraph map of it.
- **Measure, then state the measure.** Sentence lengths, the mix of short
  and long, paragraph size, and punctuation counts go in as numbers,
  scaled per ten sentences or per thousand words.
- **Name each device and say how often it appears.** Describe the
  construction; a device is a shape, not a phrase.
- **Quote nothing.** No sentence or phrase from a model text enters the
  file. Illustrations are invented and drawn from unrelated subjects.
- **Name no source.** Not the author, the publication, or the project.

## Related

`maas-writing-style` governs the team’s “we” posts and stays the default
for articles and announcements. `maas-docs-style` governs reference
documentation. Use this skill when a piece calls for a register of its
own.

## Additional resources

- `references/deadpan.md`: the deadpan register in full: stance, measured
  rhythm and paragraph shapes, moves, devices, detail, mechanics, and the
  final checklist
