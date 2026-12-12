---
kind: deployment
id: DEP-04
date: 2026-12-12
---

# What this machine can deploy today

Checked while installing BMAD into `eShopModernizing`.

| Check | Result |
|---|---|
| Clone | `eShopModernizing/` at `63bc9ec`, branch `modernize/net10`, remote `upstream` → https://github.com/dotnet-architecture/eShopModernizing.git |
| Node | v26.9.0 (plan asks for 22+) |
| npm | 11.19.1 |
| Python | 3.12.13 |
| uv | 0.12.17 |
| BMAD | Method 7.2.1, `bmad status` current. Skills installed for Grok Build under `.grok/skills/`. |
| BMF skills | All 15 `bmf-*` directories are present. `bmf-setup` was not run. |
| Scheduler | `node .grok/skills/bmf-schedule/tools/bmf-schedule.mjs` prints its usage and requires a model directory. |
| .NET SDK | Not installed. `dotnet` is not on PATH. `~/.dotnet`, `/usr/local/share/dotnet`, and Homebrew have no `dotnet`. |
| Docker client | 29.5.3 |
| Docker daemon | Not running. The socket `unix:///Users/vikashachary/.docker/run/docker.sock` is absent. |
| `.migration/` and `_bmad/config.yaml` | Not created. |

W0-1, W0-5, W0-7, and every later `dotnet` or `docker compose` command stay blocked until the SDK is installed and Docker Desktop is running. Those two gaps are [UNKNOWN-001](../../bmf/unknowns/UNKNOWN-001.md) and [UNKNOWN-002](../../bmf/unknowns/UNKNOWN-002.md).

## Mac and Windows

This Mac does not run the legacy .NET Framework 4.6/4.7/4.8 apps (MVC, Web Forms, WCF, WinForms). Characterization and WinForms builds resume on a Windows PC from the same fork and branch. Commits continue here on `modernize/net10` and are pushed to the fork, not to `dotnet-architecture/eShopModernizing`.
