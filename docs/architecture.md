# Architecture

[Website](https://solintel.org/) · [Market Intelligence](https://app.solintel.org/) · [Network Intelligence](https://app.solintel.org/network/) · [Documentation](https://solintel.org/docs/)

## Collection and intelligence

Collection records monitored events and market observations with time and provenance. Market Intelligence exposes observations and evidence. Network Intelligence derives participant and relationship context.

## Research and signal workflows

```mermaid
flowchart TD
 C[Market collection] --> M[Market Intelligence]
 C --> N[Network Intelligence]
 C --> R[On-demand historical research]
 R --> P[Passive pattern library]
 P --> H[Shadow Dynamic Ranking]
 P --> V[Pre-LIVE registered patterns]
 C --> H
 C --> V
 H --> O[Shadow signals and outcomes]
 V --> Q[Pre-LIVE signals and outcomes]
 O --> H
```

Shadow Intelligence uses Dynamic Ranking to prioritize eligible Event Only and Event+Metric patterns under their respective configured policies. Pre-LIVE Validation matches a registered set of behavioral patterns against new evidence without ranking-driven replacement. Both workflows track entry evidence and subsequent outcomes independently.

On-demand historical research preserves findings in the Pattern Library without requiring continuous discovery of new candidates. The diagram describes logical responsibilities, not physical service boundaries or a certification of runtime readiness.

Planned membership and commercial interfaces enforce access independently of core collection and research responsibilities. Internal implementation, credentials and storage remain proprietary.

See [Forward validation](forward-validation.md) and [Dynamic Ranking and Pattern Selection](adaptive-selection.md).
