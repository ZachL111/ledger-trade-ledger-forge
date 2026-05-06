# ledger-trade-ledger-forge

`ledger-trade-ledger-forge` is a compact Zig repository for trading systems, centered on this goal: Design a Zig verification harness for ledger systems, covering graph analysis, node-edge fixtures, and failure-oriented tests.

## Why This Exists

The project exists to keep a narrow engineering decision visible and testable. For this repo, that decision is how spread pressure and portfolio drift should influence a review result.

## Ledger Trade Ledger Forge Review Notes

Start with `spread pressure` and `spread pressure`. Those cases create the widest score spread in this repo, so they are the best quick check when the model changes.

## Capabilities

- `fixtures/domain_review.csv` adds cases for spread pressure and fill risk.
- `metadata/domain-review.json` records the same cases in structured form.
- `config/review-profile.json` captures the read order and the two review questions.
- `examples/ledger-trade-ledger-walkthrough.md` walks through the case spread.
- The Zig code includes a review path for `spread pressure` and `spread pressure`.
- `docs/field-notes.md` explains the strongest and weakest cases.

## Implementation Shape

The implementation keeps the scoring rule plain: reward signal and confidence, preserve slack, penalize drag, then classify the result into a review lane.

The Zig implementation avoids hidden state so fixture changes are easy to reason about.

## Local Usage

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/verify.ps1
```

## Verification

The verifier is intentionally local. It should fail if the fixture score math, lane assignment, or language-specific test drifts.

## Roadmap

The repository is intentionally scoped to local checks. I would expand it by adding adversarial fixtures before adding features.
