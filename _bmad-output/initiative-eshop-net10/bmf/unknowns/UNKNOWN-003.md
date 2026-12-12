---
id: UNKNOWN-003
kind: unknown
severity: medium
status: open
created_at: 2026-12-12T13:20:00Z
---

# Grok Build auto-load of `.grok/skills` is not proven

Checked 12 Dec 2026. `npx bmad-method@7.2.1 install -t grok` wrote Core Tools, Method 7.2.1, and all 15 `bmf-*` skills into `.grok/skills/`. That install path is verified.

Whether a new Grok Build session loads those skills without being pointed at the files was not tested. Planning doc appendix item 1 stays open for the auto-load half.

Resolution type: measurement. Open a fresh session in this repo and ask it to list `.grok/skills/bmad` without a path pasted into the prompt.
