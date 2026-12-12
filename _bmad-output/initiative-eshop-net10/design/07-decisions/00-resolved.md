---
kind: decisions
status: from-planning-doc
---

# Decisions already recorded

These are copied from `bmad_planning_doc.md` §0.2 and §2.3. This file does not reopen them.

| ID | Resolution |
|---|---|
| D1 | All three legacy apps are in scope: MVC, Web Forms, and NTier (WCF + WinForms). |
| D2 | Target runtime is .NET 10 LTS. TFM `net10.0`. WinForms uses `net10.0-windows`. |
| D4 | WCF becomes OpenAPI REST first, plus gRPC. Both are thin adapters over one application layer. |
| D5 | WinForms moves from the WCF proxy to a typed REST client, then to gRPC, and the transport is switchable. |
| D6 | Strangler fig. Legacy keeps running. EF6 moves to EF Core. Containerized. CI. |
| D8 | BMAD v7 wins on artifact locations. This initiative folder is the planning container. |
| D9 | Integration branch `modernize/net10`. One pull request per story. Proposed, not yet a remote policy. |
| D10 | BMAD v7.2.1 is the only BMAD path. `bmf-setup` is not used. |
| DEC-001 | Target runtime .NET 10 LTS (D2). |
| DEC-002 | UI is ASP.NET Core Razor or MVC micro frontends plus YARP as the BFF (D3). D3 itself is still an assumption. |
| DEC-003 | WCF replacement is REST and gRPC over one application layer. CoreWCF is rejected if recon confirms the only client is the in-repo WinForms app. |
| DEC-004 | Preserve both schemas. EF6 to EF Core 10 per DbContext (D7). D7 is proposed, pending confirmation. |
| DEC-007 | `/api/files` BinaryFormatter is replaced with JSON. Accepted divergence. |
