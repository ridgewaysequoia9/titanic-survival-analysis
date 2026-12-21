# titanic-survival-analysis
Sequoia Ridgeway | CS 82A | [Notebook](final_project_titanic.ipynb)

## Problem
Did passenger ticket class (1st, 2nd, 3rd) significantly affect Titanic survival rates?

## Data Source, License & PII
Source: [seaborn-data Titanic CSV](https://raw.githubusercontent.com/mwaskom/seaborn-data/master/titanic.csv) (upstream: Kaggle Titanic).
seaborn is BSD-3-Clause; Kaggle allows academic/non-commercial use. Historical 1912 records; names/tickets removed (no living PII).

## Cleaning (891x15 -> 891x9)
- Dropped `deck` (688 missing, 77.2%) and 6 redundant cols (`alive`, `class`, `who`, `adult_male`, `alone`, `embark_town`).
- Filled 2 `embarked` (0.2%) with mode `'S'`. Kept 177 `age` (19.9%) as `NaN`.
- Kept 107 duplicates (no IDs); dropping shifts rates slightly (1st 63.0->63.7%, 2nd 47.3->50.6%, 3rd 24.2->25.7%).

## Findings
![Survival Rate](figures/01_survival_rate.png)
![Counts](figures/02_passenger_counts.png)
![Class and Sex](figures/03_class_and_sex.png)

- Rates: 1st 63.0% (136/216), 2nd 47.3% (87/184), 3rd 24.2% (119/491).
- Chi-Square: chi2=102.89, df=2, p=4.549e-23, V=0.340 (expected >= 5; min 70.6).
- Pairwise (alpha=0.0167): all sig (1v2 p=2.320e-03, 1v3 p=1.212e-22, 2v3 p=1.225e-08).
- By sex: female 96.8/92.1/50.0%; male 36.9/15.7/13.5%. Median fare: 60.29/14.25/8.05 GBP.

## Limitations & How to Run
Observational (association, not single-cause proof); stripped IDs; 177 missing ages; n=891 subset.
Run all cells in Colab/Jupyter. Python 3.13.18, pandas 2.2.3, numpy 2.4.6, matplotlib 3.10.0, seaborn 0.13.2, scipy 1.16.3.

## AI Disclosure
Gemini helped with code structure, debugging, and verified and edited. Log: [prompt_log.md](prompt_log.md).
