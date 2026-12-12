---
id: UNKNOWN-002
kind: unknown
severity: high
status: open
created_at: 2026-12-12T13:20:00Z
---

# Docker daemon is not running

Checked 12 Dec 2026. Docker client 29.5.3 is installed. `docker info` failed: cannot connect to `unix:///Users/vikashachary/.docker/run/docker.sock`.

Blocks W0-5, the mock and sql compose profiles, and parity replay that depends on containers.

Resolution type: human-input. Start Docker Desktop, then `docker info` must succeed.
