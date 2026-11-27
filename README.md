# Do uncertainty estimates flag activity cliffs? A test on BACE-1

## Introduction

In lead optimisation, a model is most useful when it can say which of its predictions should not be trusted. Activity cliffs are the hard case: two molecules that look almost identical but differ sharply in potency. A model that has seen one of them will tend to predict the other confidently and wrongly.

This project asks a narrow question: **when a test molecule sits on an activity cliff with a training molecule, do standard uncertainty estimates go up?**

I compare three common uncertainty quantification (UQ) methods on pIC50 regression for BACE-1 inhibitors, using a scaffold split so that the test set contains only unseen chemotypes:

- an exact Gaussian process with a Tanimoto kernel,
- a deep ensemble of five MLPs,
- an MLP with Monte Carlo dropout.

**Short answer: no.** All three models make larger errors on cliff molecules, but their uncertainty barely ranks which predictions are wrong (Spearman correlation between absolute error and uncertainty between -0.02 and 0.08). The GP and the ensemble are on average *more* confident on cliff molecules than on the rest.

## Data and setup

| | |
| :--- | :--- |
| Dataset | BACE (MoleculeNet / DeepChem `bace.csv`), 1,513 molecules with pIC50 |
| Features | Morgan fingerprints, radius 2, 1,024 bits (RDKit) |
| Split | Bemis–Murcko scaffold split, seed 42: 1,210 train / 303 test, no scaffold shared between the two |
| Activity cliff | a test molecule with at least one training molecule at Tanimoto similarity ≥ 0.65 and \|ΔpIC50\| ≥ 1.5 |
| Cliff molecules | 97 of 303 test molecules (32%), 248 test–train cliff pairs |
| High-error prediction | absolute error ≥ 1.0 pIC50 unit |

Note that the cliff label uses the test molecule's measured potency, so it is an analysis tool, not something available at prediction time.

## Models

| Model | Details | Uncertainty |
| :--- | :--- | :--- |
| Tanimoto GP | Exact GP (GPyTorch), constant mean, scaled Tanimoto kernel, Gaussian likelihood; 80 Adam steps on the marginal likelihood | Predictive standard deviation (includes the learned noise term) |
| Deep ensemble (5x) | Five MLPs (1024–256–128–1, ReLU), seeds 0–4, AdamW, MSE loss, 45 epochs | Standard deviation across the five predictions |
| MC dropout | Same MLP with dropout 0.2, 30 stochastic forward passes at test time | Standard deviation across the 30 passes |

The ensemble and MC dropout models are trained with MSE and predict a mean only, so their uncertainty reflects disagreement between models or passes, not observation noise.

## Results

| Model | Test MAE | Test RMSE | Spearman(error, uncertainty) | Cliff MAE | Non-cliff MAE | Mean unc., cliff | Mean unc., non-cliff | High-error rate, cliff | High-error rate, non-cliff |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Tanimoto GP | 0.534 | 0.706 | 0.080 | 0.688 | 0.462 | 0.866 | 0.983 | 25.8% | 11.2% |
| Deep ensemble (5x) | 0.568 | 0.749 | -0.018 | 0.663 | 0.523 | 0.156 | 0.182 | 20.6% | 13.1% |
| MC dropout | 0.610 | 0.807 | -0.017 | 0.668 | 0.582 | 0.493 | 0.445 | 19.6% | 17.0% |

Overall high-error rates are 15.8% (GP), 15.5% (ensemble) and 17.8% (MC dropout). Full table: `results/summary_results.csv`.

![Uncertainty on cliff vs non-cliff molecules, and sparsification curves](results/uq_cliff_analysis.png)

## What the results show

1. **Cliffs are harder for every model.** Cliff MAE is 0.66–0.69 against 0.46–0.58 for the other test molecules. For the GP, the share of high-error predictions more than doubles on cliffs (25.8% vs 11.2%).

2. **Uncertainty does not track error.** The rank correlation between absolute error and uncertainty is close to zero for all three models. Molecule by molecule, a high uncertainty says very little about whether the prediction is wrong.

3. **The GP and the ensemble are more confident where they are less accurate.** Their mean uncertainty is lower on cliff molecules (0.866 vs 0.983, and 0.156 vs 0.182). MC dropout is the only method with higher uncertainty on cliffs (0.493 vs 0.445), and the difference is small.

4. **Rejecting uncertain predictions helps only a little, and only for the GP.** Dropping the most uncertain half of the test set lowers the GP's MAE from 0.53 to about 0.49. The ensemble and MC dropout curves are not monotone: rejecting more molecules does not reliably reduce their error.

5. **The GP is the most accurate model overall** (MAE 0.534, RMSE 0.706), ahead of the ensemble and MC dropout.

## Why this might happen

This is a hypothesis, not something the notebooks test. All three uncertainty estimates mostly measure how far a molecule is from the training data. A GP's predictive variance depends only on kernel similarity to the training set, never on the training labels, so a test molecule with a close training neighbour gets a low variance. An activity cliff is by definition a test molecule with a close training neighbour. The method is therefore most confident exactly where cliffs occur. Ensemble members trained on the same fingerprints agree for the same reason.

Distance-based uncertainty answers "is this molecule unlike what I have seen?". Activity cliffs raise a different question, "is the structure–activity relationship locally rough here?", and none of the three methods has a signal for it.

## Limitations

- One dataset, one scaffold split and one seed; no confidence intervals. With 97 cliff molecules, small differences between models (for example cliff MAE 0.663 vs 0.688) should not be read as a ranking.
- No calibration metrics yet (negative log-likelihood, interval coverage, calibration curves), so this evaluates how uncertainty *ranks* errors, not whether its scale is right.
- The cliff thresholds (0.65 and 1.5) are a single choice; results were not checked for sensitivity to them.
- No hyperparameter tuning; the two neural models share one architecture.
- Fingerprint features only; no graph or pretrained molecular representations.

## Possible next steps

- Repeat over several scaffold splits and seeds and report intervals.
- Add calibration metrics and a mean–variance ensemble trained with Gaussian negative log-likelihood.
- Test the hypothesis directly: plot uncertainty against nearest-training-neighbour similarity, and try a signal for local roughness such as the potency spread among a molecule's nearest training neighbours.

## Repository

```
notebooks/
  01_data_prep_and_cliff_detection.ipynb   load BACE, scaffold split, fingerprints, cliff detection
  02_uq_models_and_cliff_analysis.ipynb    GP, deep ensemble, MC dropout, metrics and plots
results/
  summary_results.csv
  uq_cliff_analysis.png
requirements.txt
```

## Reproducing

```
pip install -r requirements.txt
```

Run notebook 01, then notebook 02. Notebook 01 downloads the dataset and writes the arrays to `./data_processed`. Notebook 02 was run on Google Colab and reads those arrays from a Google Drive folder; to run it locally, remove the Drive cells and set `DATA_DIR = "./data_processed"`.
