---
id: CHAR-6
kind: story
epic: EPIC-CHAR
serial: 05
status: draft-constraint
source: bmad_planning_doc.md §2.2 story 6
---

# CHAR-6 — CONTRACT.md and normaliser

Epic: [EPIC-CHAR](../../02-epics/00-epic-char.md). Capability: Oracle.

## As written in the planning doc

Write normalisation rules at COG depth, plus WCF rules: DataContract compared to JSON field by field, and SOAP fault mapped to HTTP status or ProblemDetails and to gRPC status.

Acceptance criteria:

- Rules are implemented in modernization/parity/normalize.py and the C# equivalents.
- The doc and the code change together.

## Owned paths

Proposed in this design so each story can own a disjoint glob. The planning doc requires disjoint paths and does not list these globs yet.

- `modernization/CONTRACT.md`
- `modernization/parity/normalize.py`

## Predecessors

- CHAR-3

## Verification

The acceptance command cannot prove this story today. See [how to verify](../../08-verification/00-how-to-verify.md).

File 6 of 7 in this wave folder.
