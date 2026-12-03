---
adr: ADR-0003
slug: architecture
title: Software architecture
status: accepted
revision: 1
date: 2026-12-03
authors: [Tristan Rivoallan]
supersedes: []
traits:
  architecture:
    pattern: hexagonal
---

# Software architecture

## Status

Accepted

## Context

While this key is empty, an agent adding a module to this repository
invents a structure, and invents a different one each time, because it
infers from whichever file it has open. Once the value is written, it knows
where code goes and what may depend on what.

The convention comes early because it is expensive to undo: a directory
layout and dependency boundaries change one module at a time, long after
anyone stopped thinking about them.

Where the architecture is *documented* is a separate convention, proposed by
[ADR-0010](ADR-0010-architecture-documentation.md).

## Decision

**What ontrack-engineering recommends, and why.**

| Key | Recommended value | Reason |
| --- | --- | --- |
| `architecture.pattern` | `hexagonal` | **it suits agentic work**: the domain depends on no I/O, so an agent writes and tests it without a running environment, and changes an adapter without touching the domain |

The reason deserves unpacking, because it is not the usual one. A hexagonal
pattern bounds what an agent has to hold in mind to change a rule: the
domain alone, with no database, no network, no framework. It is also what
makes a change checkable without standing up an environment, so an agent
knows whether it broke something instead of assuming it did not.

**This recommendation does not bind your repository.** It holds for an
application service of moderate size. Under about 500 lines, or for a
repository that is not a service, `monolithic` is often the honest value;
and if the convention has no object here, rule `rejected`.

**Ruling: the recommendation, as is.** `hexagonal` is adopted from the track's recommendation, with no practice to observe: the repository held no code when this was ruled. Its condition holds by intent: the repository will ship an application service as a container (ADR-0012).

## Consequences

### Positive

- An agent writes and tests the domain without a running environment, and
  changes an adapter without touching the domain.
- Dependency boundaries are set before the first module, when they cost
  nothing.

### Negative

- Ports and adapters add indirection a very small service would not need.

### Neutral

- The directory layout and package names are still to be written in this
  ADR's body once the first module exists.

## Alternatives Considered

### `hexagonal`

Ports and adapters: the domain depends on no I/O.

### `layered`

Classic layers, each knowing only the next one down.

### `microservices`

Services deployed separately.

### `monolithic`

One deployable, without strong internal boundaries.

### `event-driven`

Components communicate through events.

### `soa`

Shared services, coupled through contracts.

## References

- Suggested skills: `architecture` and `system-design` from `engineering@knowledge-work-plugins`.
- [ADR-0001](ADR-0001-record-architecture-decisions.md): how ontrack-engineering ADRs are ruled on.

**The key.**

| Key | What it holds | Allowed values |
| --- | --- | --- |
| `architecture.pattern` | the pattern that structures this repository's code | `event-driven`, `hexagonal`, `layered`, `microservices`, `monolithic`, `soa` |

**One key, on purpose.** ontrack-engineering does not carry your directory layout,
package names or dependency rules: they are decided in your repository and
written in this ADR's body. The trait carries only what an agent must read
without interpreting.

**An empty key is not a value**: this one is required. The value is
written in this file and nowhere else; whoever needs it links here. See
ADR-0001 for the check command.
