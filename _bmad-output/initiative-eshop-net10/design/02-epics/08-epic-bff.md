---
id: EPIC-BFF
kind: epic
wave: '4'
status: proposed-pending-confirmation
source: 12 Dec 2026 review of bmad_planning_doc.md §2.2 and §2.7
---

# EPIC-BFF — BFF hardening

Wave: Wave 4. Capabilities: Session, data protection, /bff aggregation.

## Path boundary

`eShop.Bff session and data-protection config`

## Review

Waits on DEC-005 (Redis or SQL Server). Its files stay separate from the YARP route files owned by W0-6, W3-4, and W4-4.

## Stories

- [W4-3 Distributed session, shared keys, correlation, /bff](../03-stories/05-wave-4/02-w4-3.md)

These epic ids are the set to give `bmf-plan`. Only EPIC-CHAR is already named in the planning doc.
