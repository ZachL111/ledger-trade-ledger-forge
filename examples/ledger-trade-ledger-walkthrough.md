# Ledger Trade Ledger Forge Walkthrough

The fixture is intentionally compact, so the review starts with the cases that pull farthest apart.

| Case | Focus | Score | Lane |
| --- | --- | ---: | --- |
| baseline | spread pressure | 210 | ship |
| stress | fill risk | 179 | ship |
| edge | portfolio drift | 156 | ship |
| recovery | quote width | 185 | ship |
| stale | spread pressure | 120 | watch |

Start with `baseline` and `stale`. They create the widest contrast in this repository's fixture set, which makes them better review anchors than the middle cases.

The useful comparison is `spread pressure` against `spread pressure`, not the raw score alone.
