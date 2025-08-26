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

1. I handled missing values in the features using `ffill().bfill()`, as they might be due to non-trading days on exchanges or simply missing data.

1. I cleaned the test data by removing columns that were completely empty.

1. I merged features and targets on date_id.

1. I dropped rows with missing target values.

1. I separated X (features) and Y (targets) for further modeling.