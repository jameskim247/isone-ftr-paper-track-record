# CurrentIQ · ISO-NE FTR Trading

The strategy sells future congestion exposure and can buy some back closer to delivery.

**Simulated results · January 1, 2023 – August 31, 2026 · 44 months**  
After modeled auction execution and settlement charges. We selected this strategy after reviewing the historical period.

[One-page brief](investor-brief.pdf) · [Records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-ftr-trading)

**Record change · December 27, 2026.** This simulation replaces the [previous report](https://github.com/jameskim247/isone-ftr-paper-track-record/tree/80b80079649e72b9360f767fe666eb403d1925f1). Its results stand alone. Earlier figures and paper decisions are excluded.

## Results

| Strategy | P&L / year | Sharpe | ROC | Max drawdown | Worst month | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Core](data/strategies/core/monthly.csv)** | $438,759 | 3.10 | 36.56% | -7.96% | -$95,512 | 38 / 44 |

P&L, Sharpe and return on capital (ROC) are annualized. The largest month-end drawdown was -$95,512 on $1,200,000 of modeled funding. Intramonth losses can be larger.

![Cumulative simulated P&L and month-end drawdown](assets/performance.png)

## Trading P&L by year

| Strategy | 2023 | 2024 | 2025 | 2026 to Aug | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Core | $630,002 | $267,034 | $436,169 | $275,579 | $1,608,784 |

Each year shows the actual period covered. The 2026 column is a partial year.

[Monthly](data/strategies/core/monthly.csv) · [Annual](data/strategies/core/annual.csv) · [Capital](data/strategies/core/capital.csv)

## Risks and coverage

Linked sales and later repurchases are scored together. September through November 2026 remain estimates and are excluded. Incomplete hourly evidence prevents a daily series.

Historical simulations cannot establish executable volume or future returns. Only independently verified observations from this same strategy may extend the record. No prospective results are included.

[Contact CurrentIQ](mailto:info@currentiq.app) · [CurrentIQ](https://currentiq.app/)
