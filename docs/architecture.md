# Architecture

[Website](https://solintel.org/) · [Market Intelligence](https://app.solintel.org/) · [Network Intelligence](https://app.solintel.org/network/) · [Documentation](https://solintel.org/docs/)

## Architecture

Collection records monitored events and market observations with time and provenance. Market Intelligence exposes current observations and evidence. A separate analytical layer derives participant and relationship outcomes, refreshes results incrementally, discovers patterns and maintains validation and signal records. Collection and analysis are distinct responsibilities; delayed updates and incomplete coverage can affect freshness. Public interfaces are read-oriented; internal implementation, credentials and storage are proprietary.

## Continuous intelligence loop

Monitored events → incremental evidence → pattern discovery → forward validation → qualified selection → live signal outcomes → re-evaluation. Hourly refresh remains in place; confirmed outcome changes can trigger selection between refreshes. Compatible retained patterns preserve their activation boundary. Shadow Intelligence runs a separate evaluation workflow. See [Adaptive selection](adaptive-selection.md) and [Shadow Intelligence](shadow-intelligence.md).

## Quick start

Open Market Intelligence, select a token and inspect its event timeline, sampled market-cap chart and context. Follow a wallet or developer to inspect its observed history. In Network Intelligence, select a participant, horizon and target; compare individual results with supported combinations, ordered sequences and timing conditions. Inspect the underlying token evidence and validation status before interpreting any signal.

## Limitations

Source coverage, replay availability, sampling gaps, delayed observations and changing markets limit conclusions. Market-cap observations are not executable prices. Wallet labels and clusters do not establish ownership; developer completion and migration do not certify safety. Security and holder data may be stale or missing. The platform does not guarantee complete chain coverage or instantaneous analysis.
