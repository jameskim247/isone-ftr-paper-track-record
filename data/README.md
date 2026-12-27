# ISO-NE FTR · Data guide

All amounts use US dollars. Returns are decimal fractions. Negative drawdowns measure declines from the running high.

- [Monthly](strategies/core/monthly.csv) is the authoritative simulation by delivery month. An empty proof field indicates historical reconstruction.
- [Annual](strategies/core/annual.csv) includes partial years and resets the drawdown calculation each January.
- [Performance](strategies/core/performance.csv) reports full-period and annualized metrics.
- [Capital](strategies/core/capital.csv) records modeled funding and the denominator used for returns.
- Daily and weekly files are omitted because complete delivery-day attribution is unavailable. No monthly amount has been divided into synthetic days.

Linked sales and later repurchases are scored together. September through November 2026 remain estimates and are excluded. Incomplete hourly evidence prevents a daily series.

[Methodology](../methodology.md) · [Commitments](../commitments.csv) · [File checksums](../release.json)

Run `python3 -IB scripts/verify.py` from the repository root to check the downloaded files and recalculate the results.
