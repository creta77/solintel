# Forward validation and signals

[Website](https://solintel.org/) · [Market Intelligence](https://app.solintel.org/) · [Network Intelligence](https://app.solintel.org/network/) · [Documentation](https://solintel.org/docs/)

## Evidence populations

- **Historical WR:** resolved hit rate from the applicable full historical research population.
- **Forward WR:** resolved hit rate from eligible new signal evidence after registration or activation, according to the workflow's recorded entry rules.
- **Combined WR:** resolved hit rate across compatible historical and forward evidence, with overlapping observations reconciled where applicable. It is not an unweighted average of percentages.

Historical findings are retrospective and may reflect selection bias. Forward evidence is tracked separately; later corrections and incomplete coverage can affect results.

## Statistical methodology

For each horizon and target, a positive outcome is an observed threshold crossing after entry. A mature non-hit is negative only with adequate observation coverage; otherwise it is unknown. An unfinished non-hit is immature. Resolved rate is positives divided by positives plus negatives; the mature lower-bound rate includes unknown mature observations in its denominator. For example, 12 positives, 8 negatives and 5 unknown mature outcomes give 60% resolved and 48% mature lower bound. Wilson 95% intervals describe uncertainty, not a guarantee. Inspect support, coverage, entry market cap, sampled peak, drawdown and time to threshold. Overlapping cohorts, selection and multiple comparisons limit inference. Sampled market-cap multiples are not realized returns.

## Signal lifecycle

Entry evidence must be available at formation. Pending, stale, missing and withdrawn evidence are distinguished from valid entries. Outcomes are measured after entry. Telegram delivery depends on configuration and operational verification. See [Pre-LIVE Validation](pre-live-validation.md).
