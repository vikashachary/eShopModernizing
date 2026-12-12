---
id: CHAR-3
kind: story
epic: EPIC-CHAR
serial: 02
status: draft-constraint
source: bmad_planning_doc.md §2.2 story 3
---

# CHAR-3 — Flow catalogue

Epic: [EPIC-CHAR](../../02-epics/00-epic-char.md). Capability: Oracle.

## As written in the planning doc

Write modernization/baseline/flows.json with ordered sequences and a restart flag. Cover MVC list, paging, details, create, edit, delete, pictures, brands, and files; Web Forms plus postbacks and ViewState; and every WCF operation across happy path, not found, filter 0 and non-zero, and date boundaries.

Acceptance criteria:

- Every route and operation in INVENTORY has at least one flow.
- Every quirk has a flow tagged quirk: Qn.

## Owned paths

Proposed in this design so each story can own a disjoint glob. The planning doc requires disjoint paths and does not list these globs yet.

- `modernization/baseline/flows.json`

## Predecessors

- CHAR-1

## Verification

The acceptance command cannot prove this story today. See [how to verify](../../08-verification/00-how-to-verify.md).

File 3 of 7 in this wave folder.
