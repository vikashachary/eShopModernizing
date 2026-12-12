---
id: UNKNOWN-001
kind: unknown
severity: high
status: open
created_at: 2026-12-12T13:20:00Z
---

# .NET 10 SDK is not installed

Checked 12 Dec 2026. `dotnet` is not on PATH. These paths do not exist: `~/.dotnet/dotnet`, `/usr/local/share/dotnet/dotnet`, `/opt/homebrew/bin/dotnet`.

Blocks W0-1 and every later `dotnet build` or `dotnet test`, including deployment image builds that use the SDK.

Resolution type: human-input. Install the .NET 10 SDK, then `dotnet --list-sdks` must show a 10.x SDK (planning doc §1.5).
