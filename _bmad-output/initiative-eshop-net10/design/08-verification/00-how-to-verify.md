---
kind: verification
---

# How to verify an epic

An epic is not verified by reading it. It is verified when every story command passes and the wave milestone closes. Most of those commands need the legacy apps and the new solution running. Two gaps block that on this machine: no .NET 10 SDK, and the Docker daemon is stopped.

## Rung 1 — today, against this folder

1. Open the epic file in `02-epics/`.
2. Open each linked story. The section "As written in the planning doc" must match the cited section of `bmad_planning_doc.md` in the parent workspace.
3. Confirm the story status. `CHAR-*` and `W*-*` are the plan's ids, stored here as a draft. `CUT-*` and `RET-*` are proposed and are not in the plan.
4. Confirm no file in this tree assigns a calendar date.

This rung checks that the design was saved faithfully. It does not check behaviour.

## Rung 2 — the starter repo is present

The clone is in this repository root. These directories exist:

- `eShopLegacyMVCSolution/`
- `eShopLegacyWebFormsSolution/`
- `eShopLegacyNTier/`

That shows the starter repo is here. It does not show that an epic is done.

## Rung 3 — tools

- `dotnet --list-sdks` shows a 10.x SDK.
- `docker info` connects to a daemon.
- A Windows host exists before CHAR-2 and the WinForms build.

## Rung 4 — the oracle

Gate CHARACTERIZATION: two self-replays with 0 diffs, every inventory row covered by a flow, and `modernization/CONTRACT.md` committed. Until that gate passes, parity acceptance criteria have nothing to compare against.

## Rung 5 — the epic

For each story, run the command in its Verification section, on a branch that touches only that story's owned paths. Then run the wave's standard command in the wave file. `bmf-validate` for that wave must record VALIDATION and MILESTONE before the next wave starts.

Wave 5 also needs HUMAN GATE 4.

## What not to treat as verification

- This design folder existing.
- A green BMAD install.
- A story whose review note has been edited into the acceptance criteria before Vikash accepts the note.
