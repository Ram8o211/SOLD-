# ADR 0003: Seeded Simulation

## Status

Accepted

## Context

Simulation behavior can become difficult to test and reproduce if randomness is uncontrolled.

## Decision

Any future simulation behavior should support seeded execution so scenarios can be reproduced across development, tests, and debugging sessions.

## Consequences

- Simulation inputs should include an explicit seed when nondeterminism is involved.
- Test fixtures can rely on repeatable scenarios.
- The exact simulation engine is not selected in Phase 0.
