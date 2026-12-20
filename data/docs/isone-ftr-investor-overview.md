# CurrentIQ | ISO-NE FTR Trading

**Systematic electricity-market trading research for capital and execution partners.**

[Investor brief (PDF)](../../data/docs/currentiq-isone-ftr-investor-brief.pdf) · [Record](../../README.md)

> **Restated December 20, 2026.** Results through November 2026 are retrospective. The model fills strictly competitive bids at historical prices. Actual awards, prices and returns may differ. This replaces the prior fractional award estimate. Simulated volumes can exceed observed buyer volumes. Alternative auction assumptions can produce losses.

## Performance

January 2023 – November 2026 · 47 delivery months · Simulated results in USD

| Net P&L | Annualized Sharpe | Maximum daily drawdown |
|---:|---:|---:|
| **$7,168,243** | **2.281** | **-$174,976** |

## Cumulative P&L and drawdown

![Daily cumulative P&L and drawdown](../../data/docs/assets/performance.svg)

## Annual results

| Period | Net P&L | Sharpe | Maximum daily drawdown |
|---|---:|---:|---:|
| 2023 | $939,782 | 1.839 | -$80,161 |
| 2024 | $1,819,996 | 2.714 | -$39,074 |
| 2025 | $3,122,408 | 2.529 | -$91,319 |
| 2026 to Nov | $1,286,057 | 2.865 | -$174,976 |
| Total | $7,168,243 | 2.281 | -$174,976 |

## Risk

The worst day was April 01, 2026 (-$100,222). The weakest month was August 2026 (-$76,028). [Annual risk breakdown](../../data/risk/stress.csv)

P&L includes modeled fees and settlement adjustments. Financing, price impact and overhead are excluded. The historical simulation scales a fixed portfolio, including losses and fees. Capacity at this size is unverified. There were no actual awards. January 2023 was idle. Data through November 2026 are retrospective. Subsequent results require a pre-close paper record.

## How to read the figures

Sharpe uses mean monthly net P&L divided by its sample standard deviation, annualized with √12. Drawdown measures the decline from the previous cumulative P&L peak. Annual rows reset each January. The daily ledger groups Financial Transmission Rights by delivery date. Weekly and monthly results sum those same daily amounts. Reported periods include scheduled idle days. Daily P&L uses hourly congestion. Auction payments and fees enter on the first delivery day. Year-end restorations enter in December. Reconstructed data may include revisions.

## Data

[Daily](../../data/core/daily.csv) · [Weekly](../../data/core/weekly.csv) · [Monthly](../../data/core/monthly.csv) · [Summary](../../data/core/summary.csv)
