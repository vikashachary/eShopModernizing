---
id: CHAR-7
kind: story
epic: EPIC-CHAR
serial: 06
status: draft-constraint
source: bmad_planning_doc.md §2.2 story 7
---

# CHAR-7 — WinForms controller characterization

Epic: [EPIC-CHAR](../../02-epics/00-epic-char.md). Capability: Oracle.

## As written in the planning doc

Drive the MVP CatalogController with a fake ICatalogView and a recorded service. Assert calls and results per user action without UI automation. Add a short manual smoke script with screenshots.

Acceptance criteria:

- Controller tests assert calls and results per user action.
- baseline/winforms-smoke.md exists with screenshots.

## Owned paths

Proposed in this design so each story can own a disjoint glob. The planning doc requires disjoint paths and does not list these globs yet.

- `modernization/baseline/winforms-smoke.md`

## Predecessors

- CHAR-2

## Review note

From the 12 Dec 2026 review. This note is not part of the planning doc until it is accepted.

Whether the controller is testable without the form is still TO VERIFY.

## Verification

The acceptance command cannot prove this story today. See [how to verify](../../08-verification/00-how-to-verify.md).

File 7 of 7 in this wave folder.
