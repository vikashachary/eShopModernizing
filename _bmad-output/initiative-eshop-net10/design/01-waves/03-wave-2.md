---
kind: wave
title: Wave 2 gRPC and WinForms
status: constraint-draft
---

# Wave 2 gRPC and WinForms

EPIC-GRPC and EPIC-WIN10. The port can run beside the proto. The transport switch joins them.

## Stories

- [W2-1 catalog_service.proto and breaking-change check](../03-stories/03-wave-2/00-w2-1.md) — EPIC-GRPC
- [W2-2 gRPC service on the shared use cases](../03-stories/03-wave-2/01-w2-2.md) — EPIC-GRPC
- [W2-3 Port WinForms to net10.0-windows](../03-stories/03-wave-2/02-w2-3.md) — EPIC-WIN10
- [W2-4 Transport switch Rest or Grpc](../03-stories/03-wave-2/03-w2-4.md) — EPIC-WIN10
- [W2-5 WCF idle telemetry and retirement item](../03-stories/03-wave-2/04-w2-5.md) — EPIC-WIN10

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
