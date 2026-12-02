# Reference Capability Map – Flemish Primary Schools in Brussels

Version 0.1 · 2 December 2026 · MIT

A reference capability map and service catalogue for a typical Dutch-language primary school (basisschool) in the Brussels-Capital Region: Flemish education regulation, enrolment through LOP Brussel, support from the VGC. It describes a typical school, not a specific one.

## Files

- `reference-capability-map-v0.1.xlsx` — the source of truth (nine tabs, formulas intact). Start with the Read me tab.
- `data/*.csv` — one CSV per tab, exported from the workbook, for diffs in git.

## What is in the workbook

| Tab | Rows |
|---|---|
| Capabilities | 25, in three layers: steer and govern (C01–C08), operate (C10–C19), support (C30–C36) |
| Sub-capabilities | 113, level 3, IDs `Cxx-n` |
| Business functions | 12, target-operating-model analysis of C13 and C16, IDs `Cxx.n` |
| Services | 27, in three propositions plus shared school–family services |
| Service mapping | 76 links, one Core capability per service |
| Scenarios | 9: reference facts and two hypothetical scenarios (school group, nursery merger) |
| Glossary | 65 terms |
| Dropped from HORA | 8 |

Names follow the EDGY guidelines (verb + noun, what not how). HORA 1.0 is the reference model it started from. Operating models follow Ross, Weill and Robertson (2006).

## Status

Built from public Flemish and Brussels sources and checked in three independent QA rounds. Not yet reviewed by a school director or board. Regulation changes; verify a detail before relying on it.

## Licence

MIT, © 2026 Johan Vandewalle. Issues and pull requests welcome, in English or Dutch.
