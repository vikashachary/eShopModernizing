---
id: EPIC-GRPC
kind: epic
wave: '2'
status: proposed-pending-confirmation
source: 12 Dec 2026 review of bmad_planning_doc.md §2.2 and §2.7
---

# EPIC-GRPC — gRPC v1 adapter

Wave: Wave 2. Capabilities: C1–C4, same use cases as REST.

## Path boundary

`eShop.Contracts.Grpc, CatalogService.Api gRPC host`

## Review

Proto first, then the service. Exit is the REST equals gRPC suite for all 10 operations.

## Stories

- [W2-1 catalog_service.proto and breaking-change check](../03-stories/03-wave-2/00-w2-1.md)
- [W2-2 gRPC service on the shared use cases](../03-stories/03-wave-2/01-w2-2.md)

These epic ids are the set to give `bmf-plan`. Only EPIC-CHAR is already named in the planning doc.
