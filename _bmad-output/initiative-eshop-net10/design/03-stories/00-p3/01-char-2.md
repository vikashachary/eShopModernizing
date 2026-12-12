---
id: CHAR-2
kind: story
epic: EPIC-CHAR
serial: 01
status: draft-constraint
source: bmad_planning_doc.md §2.2 story 2
---

# CHAR-2 — Run legacy WCF

Epic: [EPIC-CHAR](../../02-epics/00-epic-char.md). Capability: Oracle.

## As written in the planning doc

Preferred host is a net48 test project on a Windows runner that self-hosts eShopWCFService.CatalogService in-process with ServiceHost and basicHttpBinding. Build against the v4.6.1 targeting pack via Microsoft.NETFramework.ReferenceAssemblies. Use SQL Server in a container or LocalDB.

Acceptance criteria:

- All 10 operations can be called from a test.

## Owned paths

Proposed in this design so each story can own a disjoint glob. The planning doc requires disjoint paths and does not list these globs yet.

- `eShopNet10/tests/eShop.Legacy.Characterization.Wcf/`

## Review note

From the 12 Dec 2026 review. This note is not part of the planning doc until it is accepted.

Windows CI does not exist until W0-7. This story needs a Windows host during characterization.

## Verification

The acceptance command cannot prove this story today. See [how to verify](../../08-verification/00-how-to-verify.md).

Command when the rung above it is unblocked:

```text
dotnet test eShopNet10/eShopNet10.slnx
The planning doc names this solution test. It does not name a per-story filter.
```

File 2 of 7 in this wave folder.
