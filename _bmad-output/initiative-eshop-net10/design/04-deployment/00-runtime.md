---
kind: deployment
id: DEP-00
---

# Runtime and hosting

Source: `bmad_planning_doc.md` §2.3, §2.4, and Wave 0.

The strangler point is YARP inside `eShop.Bff`.

- Day one, both site route sets send 100 percent of traffic to legacy.
- MVC is reached on port 5200. Web Forms is reached on port 5201. The sites share URL shapes, so they do not share one route table.
- Migrated route groups flip by config. A rollback is the same config reverted.
- New processes listen on 8080 inside containers (`ASPNETCORE_URLS=http://+:8080`).
- Containers run as non-root.
- Health endpoints are `/health` and `/health/ready`. Ready fails in SQL mode when the database is absent.
- No cloud account is assumed (open question O8).

Stories: [W0-4](../03-stories/01-wave-0/03-w0-4.md), [W0-5](../03-stories/01-wave-0/04-w0-5.md), [W0-6](../03-stories/01-wave-0/05-w0-6.md), [W3-4](../03-stories/04-wave-3/03-w3-4.md), [W4-3](../03-stories/05-wave-4/02-w4-3.md), [W4-4](../03-stories/05-wave-4/03-w4-4.md).
