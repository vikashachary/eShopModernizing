---
kind: dependencies
---

# Dependencies for constraints.yaml

Hard edges are what the scheduler must respect. Preferences are the single-stream wave order past those edges. If the scheduler reorders a preference, it reports the difference at HUMAN GATE 3, and the scheduler wins. This file does not assign dates.

| From | To | Kind |
|---|---|---|
| Gate CHARACTERIZATION | W0-8 and later parity tests | Hard |
| HUMAN GATE 1 quirk verdicts | Wave 3 and 4 acceptance that names a Q-id | Hard |
| D3 confirmed | EPIC-MVC and EPIC-WFUI shape | Hard |
| DEC-005 session store | W4-3 | Hard |
| DEC-008 retirement choice | RET-1 through RET-4 | Hard |
| W0-1 scaffold | The rest of Wave 0 | Hard |
| W0-2 and W0-3 | W1-1 and W3-1 | Hard |
| W0-6 transparent proxy | W3-4 and W4-4 | Hard |
| W1-2 API | W1-3 and W1-4, then W1-5 | Hard |
| W2-1 proto | W2-2, then W2-4 with the WinForms port | Hard |
| W3-1 and W3-2 | W3-3, then W3-4 | Hard |
| Wave 3 merge of the MFE projects | Wave 4 flavours in those projects | Hard |
| Wave 1 complete | Wave 3 start | Preference |
| Wave 2 complete | Wave 3 start | Preference |
| gRPC shipped | Idle-WCF check | Preference |
