# SOLINTEL — The Intelligence Layer for Solana

[Website](https://solintel.org/) · [Market Intelligence](https://app.solintel.org/) · [Network Intelligence](https://app.solintel.org/network/) · [Documentation](https://solintel.org/docs/)

## Introduction

SOLINTEL is a Solana market observation and evidence-based research platform. It connects token, community, wallet, exchange promotion and developer activity to study what happens after observable events. The two workspaces answer different questions: Market Intelligence shows what was observed; Network Intelligence studies recurring relationships and subsequent outcomes. SOLINTEL does not execute trades or claim fully decentralized computation.

## Market Intelligence

Discover tracks tokens associated with monitored events. Telegram Calls records community calls; Smart Wallets separates buys and sells; Cluster Wallets records first-buy activity and related wallet context. DEX Paid and DEX Boost are distinct promotion events, not proof of quality. Developer Live shows observed developer buys, sells, completion and migration, with attribution and market-cap evidence where available. Wallet profiles and trade histories distinguish collected trades from provider-reported statistics. Token context includes available security, holder and creator information. Compare the sampled USD market-cap chart and event markers with the external chart. Event market cap may be a prior or later observation; missing evidence is not fabricated. Coverage is limited to monitored sources and tokens.

## Network Intelligence

Individual analysis studies one typed participant or event category. Pairwise analysis studies two participants on the same token; multi-event analysis extends this to supported larger combinations. Sequential analysis distinguishes A then B from B then A; simultaneous observations share a step. Temporal analysis conditions a sequence on elapsed time. Build a network to compare supported combinations and inspect token-level evidence. Select 15 minutes, 1 hour, 6 hours or 24 hours and targets from 2x to 5x. Formation occurs when the final required observation becomes known; an eligible formation-time market observation is needed for entry. A combination cannot claim growth that occurred before it formed.

## Forward validation

Retrospective validation freezes candidates from an earlier chronological population and evaluates later, disjoint tokens; historical availability cannot be independently reconstructed from mutable source records. Forward validation registers candidate definitions and evaluates tokens first observed after registration, excluding previously known tokens. These modes must not be conflated. Membership and evidence are tracked separately from discovery; late corrections can affect results. Insufficient or incomplete evidence is not a pass. Even evaluated out-of-sample status does not establish profitability or statistical significance.

## Signal engine

SOLINTEL supports automatic Top 3 pattern selection and activation. When enabled, the engine reevaluates eligible out-of-sample patterns on an hourly schedule and updates the active set automatically, selecting up to three patterns that satisfy configured validation criteria. Manual activation remains available when automation is disabled. A new matching formation can enter a pending state while entry evidence is checked. Stale detections, missing entry or withdrawn evidence are distinguished from actionable records. Signal outcomes are tracked separately from discovery and validation. Optional Telegram delivery is implemented but requires configuration and activation; live notification delivery requires separate operational verification. No trade execution is provided.

## API and roadmap

Market and Network Intelligence have application read interfaces. A supported external developer API, authentication, quotas, versioned schemas and SDKs remain future work. Advanced AI training, inference and predictive products are not part of the current implementation. No release date or commercial access terms are announced.

## Documentation

- [Architecture](docs/architecture.md)
- [Market Intelligence](docs/market-intelligence.md)
- [Network Intelligence](docs/network-intelligence.md)
- [Forward validation](docs/forward-validation.md)
- [API roadmap](docs/api-roadmap.md)

## Source policy

Documentation only. Core software is proprietary. See [NOTICE](NOTICE.md).
