---
kind: wave
title: Wave 4 Web Forms and BFF
status: constraint-draft
---

# Wave 4 Web Forms and BFF

EPIC-WFUI and EPIC-BFF. The Web Forms flavour is the harder UI. BFF hardening waits on DEC-005.

## Stories

- [W4-1 Shell WebForms flavour](../03-stories/05-wave-4/00-w4-1.md) — EPIC-WFUI
- [W4-2 Catalog WebForms flavour and postbacks](../03-stories/05-wave-4/01-w4-2.md) — EPIC-WFUI
- [W4-3 Distributed session, shared keys, correlation, /bff](../03-stories/05-wave-4/02-w4-3.md) — EPIC-BFF
- [W4-4 YARP flips for the Web Forms site](../03-stories/05-wave-4/03-w4-4.md) — EPIC-WFUI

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
