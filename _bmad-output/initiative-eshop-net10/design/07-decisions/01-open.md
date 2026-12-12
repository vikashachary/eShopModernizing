---
kind: decisions
status: open
---

# Decisions that change this design

| ID | Question | What it changes |
|---|---|---|
| O1 / D3 | Razor micro frontends behind YARP, or Blazor? | EPIC-MVC, EPIC-WFUI, and the BFF route model. |
| O2 | For each quirk, preserve it or fix it as an accepted divergence? | Acceptance text for waves 3 and 4. HUMAN GATE 1. |
| O3 | After parity, collapse the two UI flavours into one UI? | No story in waves 0–4. |
| O4 / DEC-005 | Session store: Redis or SQL Server? | W4-3, and the cache wired in W0-4. |
| O5 / DEC-006 | Auth at parity: none, or OIDC in the BFF now? | Stays out of waves 0–4 unless this changes. |
| O6 / DEC-008 | Delete the legacy folders, or keep a tagged archive? | RET-1 through RET-4. |
| O7 | Consolidate the two database schemas later, or never? | No story in this design. |
| O8 | Hosting target after containers? | No cloud is assumed. Deployment in this folder is containers, YARP, and CI. |
| Serial waves | Keep waves 0–5 in order for one stream? | `constraints.yaml` either locks waves or allows NTier and MVC in parallel after Wave 0. |
