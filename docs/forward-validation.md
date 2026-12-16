# Forward validation and signals

[Website](https://solintel.org/) · [Market Intelligence](https://app.solintel.org/) · [Network Intelligence](https://app.solintel.org/network/) · [Documentation](https://solintel.org/docs/)

## Forward validation

Retrospective validation freezes candidates from an earlier chronological population and evaluates later, disjoint tokens; historical availability cannot be independently reconstructed from mutable source records. Forward validation registers candidate definitions and evaluates tokens first observed after registration, excluding previously known tokens. These modes must not be conflated. Membership and evidence are tracked separately from discovery; late corrections can affect results. Insufficient or incomplete evidence is not a pass. Even evaluated out-of-sample status does not establish profitability or statistical significance.

## Statistical methodology

For each horizon and target, a positive outcome is an observed threshold crossing after entry. A mature non-hit is negative only with adequate observation coverage; otherwise it is unknown. An unfinished non-hit is immature. Resolved rate is positives divided by positives plus negatives; the mature lower-bound rate includes unknown mature observations in its denominator. For example, 12 positives, 8 negatives and 5 unknown mature outcomes give 60% resolved and 48% mature lower bound. Wilson 95% intervals describe uncertainty, not a guarantee. Inspect support, coverage, entry market cap, sampled peak, drawdown and time to threshold. Overlapping cohorts, selection and multiple comparisons limit inference. Sampled market-cap multiples are not realized returns.

## Signal engine

SOLINTEL supports automatic Top 3 pattern selection and activation. When enabled, the engine reevaluates eligible out-of-sample patterns on an hourly schedule and updates the active set automatically, selecting up to three patterns that satisfy configured validation criteria. Manual activation remains available when automation is disabled. A new matching formation can enter a pending state while entry evidence is checked. Stale detections, missing entry or withdrawn evidence are distinguished from actionable records. Signal outcomes are tracked separately from discovery and validation. Optional Telegram delivery is implemented but requires configuration and activation; live notification delivery requires separate operational verification. No trade execution is provided.

## Limitations

Source coverage, replay availability, sampling gaps, delayed observations and changing markets limit conclusions. Market-cap observations are not executable prices. Wallet labels and clusters do not establish ownership; developer completion and migration do not certify safety. Security and holder data may be stale or missing. The platform does not guarantee complete chain coverage or instantaneous analysis.
