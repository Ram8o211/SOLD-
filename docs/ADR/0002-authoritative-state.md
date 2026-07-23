# ADR 0002: Authoritative State

## Status

Accepted

## Context

The project will need a clear source of truth for user-visible state before implementation begins.

## Decision

Authoritative state must be modeled explicitly before application code is added. Derived views, simulations, and UI state should reference that model rather than create competing sources of truth.

## Consequences

- Future implementation work should identify the authoritative state boundary first.
- Derived state should be documented as derived.
- Persistence and synchronization decisions remain outside Phase 0.
