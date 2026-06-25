# 🇬🇧 Velantrim Science Core — English Edition

**Status:** Stage 1 — Shell / Structure only. No validated data yet.

This repository will hold English-language science fact entries intended
for downstream validation and, after passing review, potential import into
Crystal-compatible knowledge systems.

## What this is NOT

- This is **not** Crystal runtime.
- This is **not** verified L3 Canon.
- Facts here have **not** passed TruthGate.
- This is **not** a translation of `science-core` (Russian source).

## Pipeline intent (future)

```
Raw English source material
        │
        ▼
  data/raw/          ← unvalidated intake
        │
        ▼
  Validation layer   ← evidence attachment, schema check, review
        │
        ▼
  registry/          ← curated, reviewed entries
        │
        ▼
  TruthGate          ← admission to Crystal canon (external process)
```

Facts become Crystal canon **only** after: validation, evidence attachment,
peer review, and explicit TruthGate admission. Nothing in this repo bypasses
that process.

## License

CC BY 4.0 — see [LICENSE](LICENSE).

## Related

- Source policy: [SOURCE_POLICY.md](SOURCE_POLICY.md)
- Data status: [DATA_STATUS.md](DATA_STATUS.md)
- Crystal bridge notes: [CRYSTAL_BRIDGE.md](CRYSTAL_BRIDGE.md)
- Schema changelog: [SCHEMA_CHANGELOG.md](SCHEMA_CHANGELOG.md)
