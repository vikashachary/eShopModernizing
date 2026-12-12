---
id: CHAR-5
kind: story
epic: EPIC-CHAR
serial: 04
status: draft-constraint
source: bmad_planning_doc.md §2.2 story 5
---

# CHAR-5 — Determinism and mock versus SQL

Epic: [EPIC-CHAR](../../02-epics/00-epic-char.md). Capability: Oracle.

## As written in the planning doc

Self-replay the baseline twice against legacy and expect 0 differences. Drop non-deterministic flows into dropped_flows with a reason. Record a mock-versus-SQL replay report.

Acceptance criteria:

- Both reports are committed: baseline/self-replay/run1 and run2, and baseline/legacy-sql-vs-mock/.

## Owned paths

Proposed in this design so each story can own a disjoint glob. The planning doc requires disjoint paths and does not list these globs yet.

- `modernization/baseline/self-replay/`
- `modernization/baseline/legacy-sql-vs-mock/`

## Predecessors

- CHAR-4

## Verification

The acceptance command cannot prove this story today. See [how to verify](../../08-verification/00-how-to-verify.md).

File 5 of 7 in this wave folder.
