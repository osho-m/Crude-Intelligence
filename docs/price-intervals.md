# Check the time between price observations

The [price history](../oil_price_timeline.csv) contains 12 observations. The notebook uses `pct_change()`, so each percentage compares one row with the previous row, regardless of the number of days between them.

```python
import pandas as pd

prices = pd.read_csv("oil_price_timeline.csv", parse_dates=["date"])
assert prices["date"].is_monotonic_increasing and prices["date"].is_unique
prices["days"] = prices["date"].diff().dt.days
prices["brent_pct"] = prices["brent_crude"].pct_change() * 100
print(prices[["date", "days", "brent_pct"]].round(2))
```

The change from 74.20 to 75.80 spans 20–24 February, or four days. The first row has no previous price. To inspect only changes one calendar day apart, select `prices.loc[prices["days"].eq(1)]` **after** calculating the changes.
