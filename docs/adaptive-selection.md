# Adaptive pattern selection

[Network Intelligence](https://app.solintel.org/network/) · [Forward validation](forward-validation.md)

## Selection policy

The automatic engine selects up to five eligible patterns. The current operating configuration targets a 2x observed market-cap multiple within 60 minutes, with at least five historical supporting tokens, five resolved validation tokens, an 80% minimum selection resolved rate and a 30% minimum Wilson lower confidence bound. Configuration may become stricter; empty slots are permitted. Small samples carry substantial uncertainty.

## Evidence and ranking

- **Forward WR:** resolved hit rate in the registered forward cohort.
- **Production WR:** resolved hit rate from actual production signal entries; unavailable until outcomes resolve.
- **Selection WR:** resolved rate used for eligibility, incorporating confirmed production evidence when available. Overlapping tokens are reconciled rather than counted twice within a pattern; confirmed actual entry outcomes take precedence for the corresponding target.
- **Ranking score:** selection rate subject to a conservative production-confidence cap when resolved production evidence exists. It is a ranking statistic, not a calibrated probability.

Original validation evidence remains separately identifiable. A token can appear in multiple different patterns, so pattern results are not independent.

## Continuous re-evaluation

The engine retains scheduled hourly refresh and also re-evaluates when confirmed live outcomes change. Early observed hits can count as positive; a non-hit requires maturity and sufficient coverage to count as negative. Pending and unknown observations do not count as confirmed failures. Qualified patterns can enter or leave the active set; compatible retained patterns preserve their activation boundary. Existing signal records remain available for outcome analysis.

The 80% floor is not a measured production success rate. Live evaluation is ongoing. Market-cap multiples are not executable or realized returns, and the system does not execute trades.
