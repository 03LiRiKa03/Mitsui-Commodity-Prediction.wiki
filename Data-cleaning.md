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

1.**Problem:** Initial filling methods failed because some columns had missing values at the very beginning with no previous data to reference.

 * **Solution:** Applied combined filling strategy - forward fill first, then backward fill for remaining gaps.



2.**Problem:** Test set contained completely empty columns (US_Stock_GOLD_adj_...) with no data at all.

 * **Solution:** Removed all entirely empty columns from test dataset.

