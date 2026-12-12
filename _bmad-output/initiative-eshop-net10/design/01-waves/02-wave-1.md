---
kind: wave
title: Wave 1 WCF to REST
status: constraint-draft
---

# Wave 1 WCF to REST

Capabilities C1–C4 on the NTier schema. EPIC-NAPI and EPIC-NWIN. REST before gRPC.

## Stories

- [W1-1 Ten WCF use cases](../03-stories/02-wave-1/00-w1-1.md) — EPIC-NAPI
- [W1-2 REST v1, OpenAPI, ProblemDetails](../03-stories/02-wave-1/01-w1-2.md) — EPIC-NAPI
- [W1-3 Differential replay of baseline/wcf](../03-stories/02-wave-1/02-w1-3.md) — EPIC-NAPI
- [W1-4 netstandard2.0 REST client](../03-stories/02-wave-1/03-w1-4.md) — EPIC-NAPI
- [W1-5 Switch legacy WinForms from WCF to REST](../03-stories/02-wave-1/04-w1-5.md) — EPIC-NWIN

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
