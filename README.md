# CDK12-cryptic-pocket-ML

Code, data and results for the machine-learning part of:

**[Enhanced-Sampling Molecular Dynamics and Machine Learning for Identifying CDK12 Cryptic-Pocket Natural-Product Binders]**
Suruchi Bhambri and Prakash C. Jha. *J. Chem. Inf. Model.*

| Folder | Contents |
|---|---|
| `notebooks/` | `comparative_models.ipynb` (model comparison) and `xgboost_hypertune.ipynb` (feature selection, tuning, COCONUT screening) |
| `data/` | `dock_smiles.csv` (1,755 ChEMBL CDK inhibitors: SMILES, FlexX dock score, Active/Inactive class), `rfecv_feature_list.csv` (274 selected features)|
| `results/` | `Predicted_Class_0_3D.sdf` (59,329 compounds predicted Active) |

## Method summary
- Labels: FlexX score <= -25 kJ/mol = Active (class 0), otherwise Inactive (class 1).
- Features: 7 RDKit descriptors plus Morgan (2048), MACCS (167), RDKit topological (2048) and atom-pair (2048) fingerprints.
- Model: XGBoost, selected from five classifiers; RFECV kept 274 features; hyperparameters tuned with Optuna (300 trials).

## Software
- Model comparison: Google Colab, Python 3.12, RDKit 2026.3.3, NumPy 2.0.2.
- Feature selection, tuning and screening: local Jupyter, Python 3.8.10, RDKit 2024.3.2, scikit-learn 1.3.2, XGBoost 2.1.4, Optuna 4.5.0, NumPy 1.24.4, SciPy 1.10.1.

## Contact
Prakash C. Jha, Central University of Gujarat, [prakash.jha@cug.ac.in].

## Zenodo
https://doi.org/10.5281/zenodo.25151847
| Folder | Contents |
|---|---|
| `results/` | `external_data.sdf`, `ML_screened_compounds.sdf`, `Predicted_Class_0.sdf`, `Predicted_Class_1.sdf`|
