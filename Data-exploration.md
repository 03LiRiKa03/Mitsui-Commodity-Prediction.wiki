# Project File Descriptions
`train.csv ` - Training Dataset
1. **Contains:** Historical data on the prices of various financial instruments;
2. **Structure:** 
   * _date_id_ - day identifier; 
   * _558 columns_ with prices for metals, currencies, stocks, and other assets;
3. **Example columns:** LME_AH_Close (aluminum price), JPX_Gold_Open (gold price), FX_USDJPY_Close (USD/JPY exchange rate);
4. **Purpose:** The main dataset for training the model;

`train_labels.csv` - Target Values
1. **Contains:** The correct answers (ground truth) for training the model;
2. **Structure:**
   * _date_id_ - day identifier;
   * _424 columns_ (target_0 - target_423) - log returns of instruments or differences between them;
3. **Purpose:** What the model needs to learn to predict;

`target_pairs.csv` - Target Instruction Manual
1. **Contains:** Formulas explaining how each target variable is calculated;
2. **Structure:**
   * target - name of the target variable (e.g., target_0);
   * lag - lag in days (how many days ahead the prediction is made for);
   * pair - calculation formula (e.g., LME_PB_Close - US_Stock_VT_adj_close);
3. **Purpose:** Explains how the targets in train_labels.csv are derived from the data in train.csv;

`test.csv `- Test Dataset
1. **Contains:** Data for the final evaluation of the model;
2. **Structure:**
   * Same structure as train.csv, but for different (future) dates;
   * Added column is_scored - flags indicating which rows will be evaluated;
3. **Purpose:** Testing the model's performance on unseen data;

`lagged_test_labels` - Lagged Target Labels Archive
1. **Contains:** Historical versions of the target values with different lags;
2. **Purpose:** Auxiliary data for model validation and debugging;

