# Missing Values

`train.csv`:
1. LME_AH_Close: 50 missing
1. LME_CA_Close: 50 missing
1. LME_PB_Close: 50 missing
1. LME_ZS_Close: 50 missing
* Reason: exchange non-trading days (weekends/holidays)
* Solution: forward fill (ffill) - propagate last valid observation

`train_labels.csv`:
1. target_0: 130 missing
1. target_1: 173 missing
1. target_2: 86 missing
...
1. target_422: 218 missing
1. target_423: 189 missing
* Reason: target cannot be calculated when any underlying instrument has missing data
* Solution: do not impute, use only complete records for training

`test.csv`:
1. LME_AH_Close: 2 missing
1. LME_CA_Close: 2 missing
1. LME_PB_Close: 2 missing
1. LME_ZS_Close: 2 missing
* Solution: forward fill (ffill) - propagate last valid observation

`target_pairs.csv`:
* No missing values

# Data Cleaning Summary

1. **Missing Values** (train.csv)
* Problem: 50 missing values in each metal column due to exchange non-trading days

* Solution: Applied forward fill + backward fill strategy

* Result: All gaps successfully filled


2. **Empty Columns** (test.csv)
* Problem: Completely empty columns (US_Stock_GOLD_adj_...)

* Solution: Removed all entirely empty columns

* Result: Test set cleaned from useless features


3. **Duplicate Check**
* Problem: Potential duplicate rows or dates

* Solution: Checked for full duplicates and date_id duplicates

* Result: 0 duplicates found


4. **Anomaly & Invalid Values Check**
* Problem: Potential technical errors in data

* Solution: Checked for negative prices, zero values, constant values, extreme large numbers

* Result: 0 technical errors found. All metal prices in realistic ranges:

1. Aluminum: 1,462.0 - 3,849.0

1. Copper: 4,630.0 - 10,889.0

1. Lead: 1,585.5 - 2,681.0

1. Zinc: 1,815.5 - 4,498.5