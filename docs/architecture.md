# Architecture

[Website](https://solintel.org/) · [Market Intelligence](https://app.solintel.org/) · [Network Intelligence](https://app.solintel.org/network/) · [Documentation](https://solintel.org/docs/)

## Responsibilities

Collection records monitored events and market observations with time and provenance. Market Intelligence exposes observations and evidence. Network Intelligence derives participant and relationship context. Collection and analysis remain distinct responsibilities.

## Current development direction

```mermaid
flowchart TD
 C[Market collection] --> M[Market Intelligence]
 C --> N[Network Intelligence]
 C --> R[On-demand historical research]
 R --> P[Passive pattern library]
 P --> S[Registered pattern evaluation]
 C --> S
 S --> O[Signals and outcomes]
 O --> H[Shadow Intelligence]
 O --> V[Pre-LIVE Validation]
```

Research is performed when needed rather than continuously rediscovering and validating every candidate. Registered-pattern evaluation consumes new evidence incrementally. Existing pattern definitions, signals and outcome statistics are preserved. The diagram describes the intended separation, not a certification of every deployed component.

Planned membership and commercial interfaces will enforce access independently of the core research and collection systems. Internal implementation, credentials and storage remain proprietary.

See [Forward validation](forward-validation.md) and [Pattern selection](adaptive-selection.md).
