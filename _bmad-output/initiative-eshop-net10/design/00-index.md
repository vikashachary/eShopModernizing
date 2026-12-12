---
kind: design-index
status: draft-constraint
date: 2026-12-12
---

# eShopModernizing .NET 10 design

Draft design for initiative `initiative-eshop-net10`. Source is [bmad_planning_doc.md](../../../../bmad_planning_doc.md) in the parent workspace, sections 2.2, 2.3, 2.4, 2.5, and 2.7.

This folder is the saved design. It is not the canonical v7 ticket tree. That tree is written later by `bmad-agent-po` from `bmf-plan`, and it keeps these ids. `bmf-schedule` has not run. There are no dates.

Named plan stories: 33. Proposed cutover and retirement slices: 9. Epics: 10.

## Waves

- [P3 characterization](01-waves/00-p3.md)
- [Wave 0 foundation](01-waves/01-wave-0.md)
- [Wave 1 WCF to REST](01-waves/02-wave-1.md)
- [Wave 2 gRPC and WinForms](01-waves/03-wave-2.md)
- [Wave 3 MVC micro frontend](01-waves/04-wave-3.md)
- [Wave 4 Web Forms and BFF](01-waves/05-wave-4.md)
- [Wave 5 cutover and retirement](01-waves/06-wave-5.md)

## Epics

- [EPIC-CHAR — Legacy characterization](02-epics/00-epic-char.md) (P3)
- [EPIC-FND — Foundation](02-epics/01-epic-fnd.md) (Wave 0)
- [EPIC-NAPI — CatalogService REST](02-epics/02-epic-napi.md) (Wave 1)
- [EPIC-NWIN — Legacy WinForms on REST](02-epics/03-epic-nwin.md) (Wave 1)
- [EPIC-GRPC — gRPC v1 adapter](02-epics/04-epic-grpc.md) (Wave 2)
- [EPIC-WIN10 — WinForms on .NET 10](02-epics/05-epic-win10.md) (Wave 2)
- [EPIC-MVC — MVC site MFE](02-epics/06-epic-mvc.md) (Wave 3)
- [EPIC-WFUI — Web Forms site MFE](02-epics/07-epic-wfui.md) (Wave 4)
- [EPIC-BFF — BFF hardening](02-epics/08-epic-bff.md) (Wave 4)
- [EPIC-CUT — Cutover and retirement](02-epics/09-epic-cut.md) (Wave 5)

## Deployment

- [Runtime and hosting](04-deployment/00-runtime.md)
- [Containers and compose](04-deployment/01-compose.md)
- [CI](04-deployment/02-ci.md)
- [Strangler, cutover, and retirement](04-deployment/03-cutover.md)
- [This machine](04-deployment/04-this-machine.md)

## Review

- [Findings](05-findings/00-b1.md) (B1 through K5, serial files 00–17)
- [Dependencies](06-dependencies/00-edges.md)
- [Resolved decisions](07-decisions/00-resolved.md)
- [Open decisions](07-decisions/01-open.md)
- [How to verify an epic](08-verification/00-how-to-verify.md)
- [Traceability](08-verification/01-traceability.md)

## Confirm before bmf-plan

1. O1 / D3: Razor micro frontends behind YARP, or Blazor.
2. Keep waves 0–5 serial for one stream.
3. Use these ten epic ids as the `bmf-plan` input.
