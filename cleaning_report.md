# Data Cleaning & Missing Value Handling — Report

## Datasets analyzed
- House Prices Dataset (train.csv)
- Medical Appointment No Shows (medical_appointments.csv)

## Key Cleaning Steps
1. Identified missing values using `df.isnull().sum()`.
2. Visualized missing data with simple bar charts (`missing_count.plot.bar()`).
3. Numerical imputation:
   - Use **median** for skewed numeric columns.
   - Use **mean** for roughly symmetric distributions.
4. Categorical imputation:
   - Use **mode** (most frequent value).
5. Dropped columns with >70% missing values (review before dropping).
6. Validated dataset:
   - Compared shape before and after cleaning.
   - Checked for remaining nulls.
7. Saved cleaned datasets as `datasets/cleaned_<originalname>.csv`.

## Observations
- Imputation choices were driven by distributions.
- Dropping high-missing columns reduced noise but may remove important features; document reasons.
- Imputed datasets are saved for downstream modeling.

## Deliverables
- Cleaned dataset files (saved in `datasets/`)
- Jupyter notebook with code and explanations
