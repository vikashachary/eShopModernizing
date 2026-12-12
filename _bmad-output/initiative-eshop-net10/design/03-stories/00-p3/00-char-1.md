---
id: CHAR-1
kind: story
epic: EPIC-CHAR
serial: 00
status: draft-constraint
source: bmad_planning_doc.md §2.2 story 1
---

# CHAR-1 — Run legacy MVC and Web Forms

Epic: [EPIC-CHAR](../../02-epics/00-epic-char.md). Capability: Oracle.

## As written in the planning doc

Write modernization/parity/legacy/setup-legacy.sh and start-legacy.sh with modes mvc, webforms, and mvc-sql. The planning doc follows the COG approach: Mono 6.12 plus xsp4 on Linux, harness-only edits on a throwaway copy, and SQL Server 2022 in Docker for SQL mode.

Acceptance criteria:

- A single command starts each app.
- The probe never renders a catalog page (COG Q4 warm-up effect).
- Repo sources are untouched (git status is clean).

## Owned paths

Proposed in this design so each story can own a disjoint glob. The planning doc requires disjoint paths and does not list these globs yet.

- `modernization/parity/legacy/setup-legacy.sh`
- `modernization/parity/legacy/start-legacy.sh`

## Verification

The acceptance command cannot prove this story today. See [how to verify](../../08-verification/00-how-to-verify.md).

Command when the rung above it is unblocked:

```text
modernization/parity/legacy/start-legacy.sh mvc
```

File 1 of 7 in this wave folder.
