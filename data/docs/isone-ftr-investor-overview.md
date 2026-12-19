# CurrentIQ | ISO-NE FTR Trading

**Systematic electricity-market trading research for capital and execution partners.**

[Investor brief (PDF)](../../data/docs/currentiq-isone-ftr-investor-brief.pdf) · [Record](../../README.md)

> **Under revision (December 19, 2026).** A review of the auction assumptions behind these simulated results found that alternative treatments of competing bids produce materially different results, including losses. The figures below should not be relied on as representative of expected performance. They will be replaced when the review is complete.

## Performance

January 2023 – November 2026 · 47 delivery months · Simulated results in USD

| Net P&L | Annualized Sharpe | Maximum daily drawdown |
|---:|---:|---:|
| **$6,963,938** | **2.274** | **-$171,737** |

## Cumulative P&L and drawdown

![Daily cumulative P&L and drawdown](../../data/docs/assets/performance.svg)

## Annual results

| Period | Net P&L | Sharpe | Maximum daily drawdown |
|---|---:|---:|---:|
| 2023 | $911,908 | 1.830 | -$78,867 |
| 2024 | $1,766,418 | 2.706 | -$38,938 |
| 2025 | $3,036,767 | 2.525 | -$89,413 |
| 2026 to Nov | $1,248,846 | 2.851 | -$171,737 |
| Total | $6,963,938 | 2.274 | -$171,737 |

## Risk

The worst day was April 01, 2026 (-$98,293). The weakest month was August 2026 (-$74,648). [Annual risk breakdown](../../data/risk/stress.csv)

P&L includes modeled fees and settlement adjustments. Financing, price impact and overhead are excluded. The historical simulation scales a fixed portfolio, including losses and fees. Capacity at this size is unverified. There were no actual awards. January 2023 was idle. Data through November 2026 are retrospective. Subsequent results require a pre-close paper record.

## How to read the figures

Sharpe uses mean monthly net P&L divided by its sample standard deviation, annualized with √12. Drawdown measures the decline from the previous cumulative P&L peak. Annual rows reset each January. The daily ledger groups Financial Transmission Rights by delivery date. Weekly and monthly results sum those same daily amounts. Reported periods include scheduled idle days. Daily P&L uses hourly congestion. Auction payments and fees enter on the first delivery day. Year-end restorations enter in December. Reconstructed data may include revisions.

## Data

[Daily](../../data/core/daily.csv) · [Weekly](../../data/core/weekly.csv) · [Monthly](../../data/core/monthly.csv) · [Summary](../../data/core/summary.csv)
