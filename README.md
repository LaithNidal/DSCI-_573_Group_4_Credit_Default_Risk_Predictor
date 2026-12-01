# DSCI 573 Group 4: Credit Default Risk Predictor

DSCI 573 project: predicting whether a Home Credit applicant will default on their loan
(binary classification, target `TARGET`: 1 = payment difficulties, 0 = repaid).

Dataset: [Home Credit Default Risk (Kaggle)](https://www.kaggle.com/c/home-credit-default-risk). Only the labelled `application_train.csv` is used.

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```bash
git clone <repo-url>
cd DSCI-_573_Group_4_Credit_Default_Risk_Predictor
uv sync                 # creates .venv with all dependencies
uv run jupyter lab      # open notebooks/milestone1.ipynb
```

To add a package, use `uv add <package>` and commit the updated `pyproject.toml` and `uv.lock`
(no `!pip install` in the notebook).

## Data

Data is **not** committed. Download `application_train.csv` from Kaggle and put it in `data/raw/`:

```
data/
├── raw/application_train.csv      # from Kaggle (not committed)
└── processed/                     # train/test split written by Section 2 (not committed)
```

## Repository structure

```
notebooks/milestone1.ipynb   # main deliverable (Sections 1-9)
src/                         # reusable helper code (optional)
data/                        # local only, see above
```

## Submission

Restart and run all, commit the notebook with its outputs, then create the `v0.1.0` release.
