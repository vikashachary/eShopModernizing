---
kind: wave
title: Wave 3 MVC micro frontend
status: constraint-draft
---

# Wave 3 MVC micro frontend

EPIC-MVC. C1, C2, C3, and C5 for the MVC site. YARP flips are last, one route group at a time.

## Stories

- [W3-1 Storefront API and legacy compat endpoints](../03-stories/04-wave-3/00-w3-1.md) — EPIC-MVC
- [W3-2 Shell Mvc flavour](../03-stories/04-wave-3/01-w3-2.md) — EPIC-MVC
- [W3-3 Catalog Mvc flavour](../03-stories/04-wave-3/02-w3-3.md) — EPIC-MVC
- [W3-4 YARP flips for the MVC site](../03-stories/04-wave-3/03-w3-4.md) — EPIC-MVC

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
