# Regression_Task
Regression task w RandomForest
The dataset is inspected using descriptive statistics to understand distributions, data types, missing value patterns, and the range of categorical variables.
Feature Engineering
New aggregate features are derived from the raw data using group-level statistics. For example, the mean and max payment period are calculated per age group, and mean/max transaction amounts are computed per transaction type and merchant location. These features help capture behavioural patterns that are not visible at the individual row level.
Preprocessing
Identifier and administrative columns that carry no predictive signal (such as customer ID, account number, and transaction date) are dropped. Missing values are imputed using the mode of each column. All categorical variables are label-encoded to convert them into a numeric format suitable for tree-based models.
Model Training
A Random Forest Regressor is trained on 80% of the data, with the remaining 20% held out for evaluation. The model's performance is assessed using MAE, MSE, RMSE, and R² — reported separately for both training and test sets to monitor overfitting.
Feature Selection
Feature importances from the trained model are extracted and ranked. The top 9 most informative features are selected for a refined model, reducing noise and improving generalisation.
Hyperparameter Tuning
A randomised search over the hyperparameter space is performed using 3-fold cross-validation across 50 candidate combinations. Parameters tuned include the number of trees, maximum tree depth, number of features considered at each split, and minimum samples required at leaf nodes.
Deployment
The optimised model is applied to the deployment dataset. The same feature engineering, preprocessing, and encoding steps are repeated on the new data before inference. Predicted salary values are appended as a new column to the deployment DataFrame.
