---
kind: deployment
id: DEP-03
---

# Strangler, cutover, and retirement

Source: planning doc §2.7 Wave 5 and §3.1 item 8.

Per capability the sequence is shadow, switch, observe.

- Shadow mirrors read traffic to the new path and compares it with the normaliser.
- Switch is the YARP route flip, repeated per environment. Development flips happen in W3-4 and W4-4.
- Observe compares health, error rate, and latency with legacy for an agreed window.

Retirement per legacy component is switch, observe, disable, remove references, delete. DEC-008 chooses delete versus a tagged archive. Rollback is documented and exercised (the route-file revert in W3-4 and W4-4).

Final evidence: `modernization/parity/report/parity-report.html` and `.json`, with side-by-side screenshots for both sites and the WCF operation table.

HUMAN GATE 4 signs the cutover. Then `bmad-retrospective`.
