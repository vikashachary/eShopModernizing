---
kind: wave
title: Wave 0 foundation
status: constraint-draft
---

# Wave 0 foundation

BMF enforces foundation first. Eight stories, EPIC-FND. The next wave stays locked until VALIDATION and MILESTONE.

## Stories

- [W0-1 Scaffold eShopNet10](../03-stories/01-wave-0/00-w0-1.md) — EPIC-FND
- [W0-2 Domain and application from both models](../03-stories/01-wave-0/01-w0-2.md) — EPIC-FND
- [W0-3 EF Core contexts, HiLo, mocks, seed](../03-stories/01-wave-0/02-w0-3.md) — EPIC-FND
- [W0-4 Config, logging, and health](../03-stories/01-wave-0/03-w0-4.md) — EPIC-FND
- [W0-5 Containers and compose profiles](../03-stories/01-wave-0/04-w0-5.md) — EPIC-FND
- [W0-6 BFF with all traffic on legacy](../03-stories/01-wave-0/05-w0-6.md) — EPIC-FND
- [W0-7 CI, including the Windows job](../03-stories/01-wave-0/06-w0-7.md) — EPIC-FND
- [W0-8 In-proc transcript parity tests](../03-stories/01-wave-0/07-w0-8.md) — EPIC-FND

## Standard verification command

Defined in Wave 0 and reused. It cannot run until the .NET 10 SDK, Docker, and the parity harness exist.

```bash
dotnet build eShopNet10/eShopNet10.slnx -warnaserror
dotnet test  eShopNet10/eShopNet10.slnx
docker compose -f eShopNet10/docker-compose.yml --profile mock up -d --build
python3 modernization/parity/replay.py --mvc-url http://127.0.0.1:5200 --webforms-url http://127.0.0.1:5201 \
  --restart-cmd-mvc 'modernization/parity/net10/start-net10.sh mvc' \
  --restart-cmd-webforms 'modernization/parity/net10/start-net10.sh webforms' \
  --known-divergences modernization/parity/known-divergences.json --report-dir /tmp/parity
```
