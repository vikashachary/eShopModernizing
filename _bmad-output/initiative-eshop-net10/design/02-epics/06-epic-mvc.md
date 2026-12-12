---
id: EPIC-MVC
kind: epic
wave: '3'
status: proposed-pending-confirmation
source: 12 Dec 2026 review of bmad_planning_doc.md §2.2 and §2.7
---

# EPIC-MVC — MVC site MFE

Wave: Wave 3. Capabilities: C1, C2, C3, C5 for the MVC site.

## Path boundary

`Storefront.Api, Mfe Mvc flavour, BFF MVC route file`

## Review

Split W3-1 and W3-3 along pictures, reads, writes, and compat APIs. Flip one read route through YARP before the rest of the catalog UI.

## Stories

- [W3-1 Storefront API and legacy compat endpoints](../03-stories/04-wave-3/00-w3-1.md)
- [W3-2 Shell Mvc flavour](../03-stories/04-wave-3/01-w3-2.md)
- [W3-3 Catalog Mvc flavour](../03-stories/04-wave-3/02-w3-3.md)
- [W3-4 YARP flips for the MVC site](../03-stories/04-wave-3/03-w3-4.md)

These epic ids are the set to give `bmf-plan`. Only EPIC-CHAR is already named in the planning doc.
