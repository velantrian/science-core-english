# SOURCE_POLICY.md

## Purpose

This document defines what sources are acceptable for intake into
`science-core-english` and what is explicitly prohibited.

---

## Acceptable sources

- Primary English-language scientific literature (peer-reviewed papers,
  textbooks, official data releases).
- Publicly licensed reference datasets with attribution.
- Directly authored English fact entries with cited evidence.

---

## Prohibited

1. **Direct translation of `science-core` (Russian) entries.**
   Content from the `velantrian/science-core` repository must not be
   translated and imported as if it were independently sourced English data.
   Each entry in this repository must stand on its own English-language
   evidence chain.

2. **Unsourced or unattributed facts.**
   Every entry must carry at least one citable reference before being
   admitted to `registry/`.

3. **Unvalidated bulk import.**
   Batch imports must pass schema validation and human review before
   reaching `registry/`.

4. **`registry/collected_en.json`** must not be created by automated
   copy/translate pipelines. It is the output of the review process, not
   the input.

---

## Attribution requirement

All data published here falls under CC BY 4.0. Contributors must ensure
that any incorporated third-party content is compatible with this license
and that attribution is recorded in the entry metadata.
