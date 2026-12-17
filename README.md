Meridian Ready Mix – Concrete Strength PredictionMachine learning project that predicts the compressive strength (MPa) of concrete mixes from ingredient quantities and curing age.Dataset
Source file: concrete_strength.csv
1,030 samples
Features (all continuous):
cement_kg_m3
blast_furnace_slag_kg_m3
fly_ash_kg_m3
water_kg_m3
superplasticizer_kg_m3
coarse_aggregate_kg_m3
fine_aggregate_kg_m3
age_days

Target: compressive_strength_mpa
Notes on the data
Zeros in slag, fly ash and superplasticizer are real (ingredient not used), not missing values.
25 exact duplicate rows are present.
~427 unique mixes; many mixes were tested at multiple ages.
Notebook structure (Meridian_Ready_Mix.ipynb)
Data preparation – load data, inspect shape/dtypes, summary statistics + skewness, check duplicates and zeros.
Exploratory analysis – distributions, correlations, relationships with strength.
Modeling – train/test split, baseline models (including Random Forest).
Hyperparameter tuning – Grid/Random search on Random Forest.
Evaluation – RMSE and R² on the test set; predicted-vs-actual scatter plot with perfect-prediction line.
Typical results (from the notebook)
Untuned Random Forest RMSE is reported in the notebook.
Tuned Random Forest improves the error and produces the scatter plot shown at the end of the modeling section.
