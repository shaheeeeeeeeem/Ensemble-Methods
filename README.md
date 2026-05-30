# Ensemble Methods

This repository contains a Jupyter notebook exploring ensemble learning techniques with scikit-learn.

## Contents

- `notebooks/ensemble_methods.ipynb` - examples of voting classifiers, bagging, random forests, extra trees, AdaBoost, gradient boosting, histogram gradient boosting, and stacking.
- `requirements.txt` - Python packages needed to run the notebook.

## Methods Covered

- Hard and soft voting classifiers
- Bagging with decision trees
- Random forests and extra trees
- AdaBoost
- Gradient boosting
- Histogram gradient boosting pipeline setup
- Stacking classifiers

## Getting Started

Create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook notebooks/ensemble_methods.ipynb
```

## Notes

The examples use built-in scikit-learn datasets such as `make_moons` and `load_iris`, so no external dataset download is required for the main notebook examples.
