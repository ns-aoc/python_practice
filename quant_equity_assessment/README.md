# Quantitative Equity Research — NumPy & pandas Assessment Dataset

All data is synthetic and generated for interview practice. It does not represent actual securities, companies, prices, or trades.

## Files
- `prices.csv`: daily OHLCV and adjusted-close observations for eight fictional equities.
- `security_master.csv`: company reference data, classifications, shares outstanding, and beta.
- `fundamentals.csv`: quarterly financial snapshots.
- `benchmark.csv`: daily benchmark levels and returns.
- `trades.csv`: simulated executions with timestamps, side, quantity, price, commission, and venue.

## Suggested loading
```python
from pathlib import Path
import numpy as np
import pandas as pd

DATA = Path("path/to/this/folder")
prices = pd.read_csv(DATA / "prices.csv", parse_dates=["date"])
security_master = pd.read_csv(DATA / "security_master.csv", parse_dates=["ipo_date"])
fundamentals = pd.read_csv(DATA / "fundamentals.csv", parse_dates=["fiscal_period"])
benchmark = pd.read_csv(DATA / "benchmark.csv", parse_dates=["date"])
trades = pd.read_csv(DATA / "trades.csv", parse_dates=["timestamp"])
```

## Conventions
- Prices are in USD; volume is shares.
- Financial statement amounts are USD millions.
- `shares_outstanding_m` is millions of shares.
- Trade side is `BUY` or `SELL`; trade quantity is positive.
- Dates use business-day observations, but not every security has a complete panel.
- No external libraries beyond Python, NumPy, and pandas are required.

## Assessment guidance
The data intentionally contains data-quality and alignment issues. Do not assume that keys are unique, that every ticker has an observation on every date, or that all numeric fields are complete and valid. Validate assumptions before relying on a merge or calculation.

No solutions are included. The task sheet is separate from this dataset.
