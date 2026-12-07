# Predicting 30-Day Hospital Readmission Among Patients With Diabetes

CMPT 455 Data Mining project by Diego Alejandro Salazar Sarmiento and Brandan Kwok.

We predict whether a patient with diabetes will be readmitted to hospital within 30 days of discharge, using the
Diabetes 130-US Hospitals dataset (101,766 encounters, 1999-2008).

## Contents

| File | What it does | Open in Colab |
|---|---|---|
| `notebooks/01_preprocessing_eda.ipynb` | Exploratory data analysis and preprocessing (Phase 2) | [Open](https://colab.research.google.com/github/brandankwok/cmpt455-diabetes-readmission-prediction/blob/main/notebooks/01_preprocessing_eda.ipynb) |
| `notebooks/02_final_delivery.ipynb` | Clustering, outlier detection, feature selection, classification and tuning (final delivery) | [Open](https://colab.research.google.com/github/brandankwok/cmpt455-diabetes-readmission-prediction/blob/main/notebooks/02_final_delivery.ipynb) |
| `reports/` (GitHub only) | Reports of both phases | |

The notebooks are saved with their outputs, so all results can be read without running them.

## How to run

The two notebooks are independent: each one runs top to bottom on its own, without edits or uploads.

**Google Colab**
1. Open a notebook with the links above, or upload the `.ipynb` file at <https://colab.research.google.com>.
2. Select *Runtime > Run all*. No GPU is needed.

**Kaggle**
1. Select *Create > New Notebook*, then *File > Import Notebook*, and upload the `.ipynb` file.
2. In the notebook settings, turn *Internet* on (needed to download the dataset), then select *Run All*.

**Locally (Python 3.10 or newer)**
```
pip install numpy pandas scipy scikit-learn imbalanced-learn matplotlib seaborn jupyter
jupyter notebook notebooks/02_final_delivery.ipynb
```

**Run time.** Notebook 01 takes about 2 minutes. Notebook 02 takes about 25 minutes on a recent laptop and about 45 when
limited to 2 CPU cores, so allow an hour or more on the free tier of Colab or Kaggle and keep the tab open. To shorten it by
about a third, set `QUICK_RUN = True` in the first code cell: this skips the two slowest experiments and gives the same final
models.

Each notebook writes its figures to a `figures/` folder and its processed data to a `processed/` folder next to it.

## Dataset

The dataset is not included in the ZIP file. **The notebooks download it automatically** from the UCI Machine Learning
Repository (or from this GitHub repository if UCI is not available).

To get it by hand, download the ZIP from
<https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008> and put `diabetic_data.csv` and
`IDS_mapping.csv` in a `data/` folder next to the notebook.

> J. Clore, K. Cios, J. DeShazo, and B. Strack. Diabetes 130-US Hospitals for Years 1999-2008 [Dataset].
> UCI Machine Learning Repository, 2014. <https://doi.org/10.24432/C5230J> (CC BY 4.0)

## Reproducibility

All random steps use a fixed seed (42). The saved outputs of notebook 02, which are the numbers in the final report, were
produced with the versions on Google Colab in December 2026: scikit-learn 1.6.1, pandas 2.2.3, numpy 2.4.6, scipy 1.16.3 and
imbalanced-learn 0.14.2. The notebooks also run on newer versions (tested with scikit-learn 1.9.1 and pandas 3.0.6), but the
cross-validation folds differ there, so the results change slightly. To get the same numbers, run
`pip install scikit-learn==1.6.1` first.
