# Uncertainty Quantification on BACE Activity Cliffs

Comparing **Exact Tanimoto Gaussian Process**, **5-Model Deep Ensemble**, and **MC Dropout Bayesian Neural Network** on continuous $pIC_{50}$ regression for the **BACE** dataset (~1,513 molecules) under **Bemis–Murcko scaffold splitting**.

## Setup & Definitions
- **Features:** 1,024-bit Morgan fingerprints (radius 2).
- **Split:** Bemis–Murcko scaffold split (80/20 target train/test).
- **Activity Cliff Criterion:** Test–train compound pair with Tanimoto similarity $\ge 0.65$ and potency gap $|\Delta pIC_{50}| \ge 1.5$.
- **High-Error Threshold:** $|\hat{y} - y| \ge 1.0\ pIC_{50}$ unit.

## Results Summary

| Model | Test MAE | Test RMSE | Spearman(Err, Unc) | Cliff MAE | Non-Cliff MAE | Cliff Unc | Non-Cliff Unc | Overall ErrRate ($\ge 1.0$) | Cliff ErrRate ($\ge 1.0$) | Non-Cliff ErrRate ($\ge 1.0$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Tanimoto GP** | 0.534 | 0.706 | 0.080 | 0.688 | 0.462 | 0.866 | 0.983 | 0.158 | 0.258 | 0.112 |
| **Deep Ensemble (5x)** | 0.568 | 0.749 | -0.018 | 0.663 | 0.523 | 0.156 | 0.182 | 0.155 | 0.206 | 0.131 |
| **MC Dropout BNN** | 0.610 | 0.807 | -0.017 | 0.668 | 0.582 | 0.493 | 0.445 | 0.178 | 0.196 | 0.170 |

## Key Findings
- **Activity cliffs are harder across all models:** Cliff MAE (`0.663–0.688`) and cliff error rates (`19.6%–25.8%`) are consistently higher than non-cliff MAE (`0.462–0.582`) and non-cliff error rates (`11.2%–17.0%`).
- **Tanimoto GP** achieves the lowest overall MAE (`0.534`), RMSE (`0.706`), and non-cliff error (`0.462`), and shows the cleanest error reduction along the sparsification curve when rejecting high-uncertainty predictions.
- **MC Dropout BNN** is the only model with higher mean uncertainty on cliff molecules (`0.493`) than non-cliff molecules (`0.445`), and records the lowest cliff error rate (`0.196`).

## Plots
- `results/uq_cliff_analysis.png`: Mean uncertainty on cliff vs. non-cliff molecules and error-vs-rejection sparsification curves.
- `results/top_cliff_errors_grid.png`: Highest-error activity cliff test molecules with true vs. predicted $pIC_{50}$ and uncertainties.
