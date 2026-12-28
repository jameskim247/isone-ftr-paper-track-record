# ISO-NE FTR · Methodology

The historical simulation covers 44 delivery months from January 2023 through August 2026.

## Auctions and settlement

Results combine linked sales and repurchases for the same delivery. Four January observations have no exposure. September through November 2026 estimates are excluded.

The model estimates partial awards and changes in clearing prices. Published prices alone do not determine available volume. For each delivery, the calculation multiplies modeled awards by the congestion settlement less auction costs, payout reductions and applicable per-unit fees. It deducts bid charges even on unfilled orders where applicable. The figures exclude corporate overhead and income on idle cash.

## Performance measures

Annualized trading P&L equals 12 times average monthly P&L. Sharpe divides that average by the sample standard deviation of monthly P&L and multiplies by the square root of 12. Months with no exposure count as zero. Drawdown measures the decline from the highest cumulative balance, starting at zero. Each annual row resets drawdown in January and reports the return earned over the months shown.

The main record uses monthly balances because hourly coverage is incomplete. Larger losses can occur within a month.

## Capital and stress

Annual return on capital (ROC) divides annualized trading P&L by the unrounded modeled funding in [capital.csv](data/strategies/core/capital.csv). Actual credit requirements depend on the account.

The modeled budget of $1,200,000 covers collateral and stress reserves. A thinner-market scenario assumes tougher execution and lower positive payouts. In that scenario, annualized P&L was about $233,000 and Sharpe was 2.17.

[CSV guide](data/README.md) · [All markets](https://github.com/jameskim247/currentiq-ftr-trading)
