# DATA_STATUS.md

Last updated: 2026-06-25

## Current State

| Location         | Count | Status                        |
|------------------|-------|-------------------------------|
| `data/raw/`      | 0     | Empty — intake not yet open   |
| `registry/`      | 0     | Empty — no reviewed entries   |
| `output/`        | 0     | Empty — no generated output   |

## Validation pipeline status

- [x] Schema defined (`schema.json` — mirror of Velantrim Fact v3.2)
- [ ] Intake process documented
- [ ] First batch of raw entries ingested
- [ ] First batch reviewed and moved to registry
- [ ] TruthGate submission attempted

## Notes

No facts have been entered, validated, or copied from any other repository.
`registry/collected_en.json` does not exist and must not be created without
a full validated batch passing review.
