# CRYSTAL_BRIDGE.md

## Relationship to Crystal

`science-core-english` is an **upstream staging repository**.
Crystal (velantrian/velantrim-exocortex-crystal) is one possible
**downstream consumer**, not a dependency or runtime of this repo.

---

## What this means in practice

| This repo does…                              | This repo does NOT…                         |
|----------------------------------------------|---------------------------------------------|
| Collect and validate English science facts   | Run inside Crystal                          |
| Maintain a schema compatible with import     | Hold L3-canon status                        |
| Provide a reviewed registry for export       | Bypass TruthGate                            |
| Document its Crystal-bridge format           | Automatically sync to Crystal               |

---

## Import path (future / speculative)

When a batch of registry entries is ready for Crystal consideration:

1. Entries in `registry/` are exported to a bridge format.
2. The export is submitted to Crystal's TruthGate review process.
3. Reviewers attach or verify evidence, assign canon level.
4. Only entries that pass TruthGate are admitted to Crystal L3 canon.

No automated push, no silent sync. The bridge is a deliberate, gated step.

---

## Out of scope

- This file does not describe Crystal's internal architecture.
- This repo does not modify or read from `velantrian/velantrim-exocortex-crystal`.
