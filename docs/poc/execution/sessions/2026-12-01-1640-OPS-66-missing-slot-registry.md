# Session 2026-12-01 16:40 WAT · OPS-66 (MISSING_SLOT in the state registry)

## Session summary
- What changed: `docs/engineering/state-registry.md`: `MISSING_SLOT` added to the core reason codes, marked [REC] on the terms of ruling A795 (interim).
- Why: noema#1119 (CON-05) added `MISSING_SLOT` to the contract schema and to the vendored copy of this registry; noema's `contracts` check requires the registry and the schema to agree, and its `docs-drift` check requires the copy to match this original. Only this original can satisfy both, so it carries the code. The registry's reason-code row already lists codes added by a ruling (A254) as [REC].
- Risks, and how they are contained: one token and one sentence in a derived register; the row is the registry's normative value list, so the change cites its decision record (A795).
- Tests added: none. Conflicts raised: none (the Steward's earlier OPS-65 question is answered this way).

## Pre-work for the next agent
- Exact next step: after this merges, re-point the noema copies (the registry copy gains `MISSING_SLOT`), which turns `docs-drift` and `contracts` green on noema.
- Open questions (owner): whether both founders confirm `MISSING_SLOT` (the [REC] label stays until they do).
- Do not touch: docs#221; merged records.
