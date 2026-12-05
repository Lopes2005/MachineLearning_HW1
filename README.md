# Breast Cancer Classification with Decision Trees

A Python notebook that compares decision trees on a breast cancer dataset and
uses TreeSHAP to explain predictions. It shows how feature screening and a
tree's minimum split size affect accuracy, and how to inspect the features
driving an individual model's predictions.

## Data

The included [breast_cancer.csv](breast_cancer.csv) contains 569 observations,
30 numeric features describing cell nuclei, and a diagnosis label. The label
is M for malignant or B for benign. The notebook reads the CSV from the
repository root.

## Run locally

Use Python 3.12 and launch JupyterLab from the repository root.

~~~sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab G045_notebook.ipynb
~~~

Select the Python kernel for this environment and run all cells. The
[notebook](G045_notebook.ipynb) produces a feature ranking, an accuracy
comparison, a diagram of the chosen tree, and SHAP bar and beeswarm plots.

## Method and results

1. Rank features using an ANOVA F-test and retain those with p-values of 0.05 or less.
2. Compare six minimum split sizes on a reproducible 80/20 stratified split.
   When test accuracies tie, pick the larger minimum split size.
3. Refit the selected tree and use TreeSHAP to explain its predicted probability
   of malignancy. The notebook checks that the SHAP contributions reconstruct
   the model's predicted probabilities.

| Result | On this split |
| --- | --- |
| Selected minimum samples per split | 10 |
| Test accuracy | 92.98% |
| Most influential features by mean absolute SHAP | Worst perimeter and worst concave points |

## Limitations

Feature screening uses the full dataset, and model selection uses test accuracy.
The reported score describes this experiment. For an independent estimate, fit
feature selection inside each training fold, tune the tree within cross-validation,
and evaluate once on an untouched test set. The example is an exploration of a
dataset and model, with no clinical validation.

## Credits

Developed by Group G045. The [original repository](https://github.com/guiesteves05/MachineLearning_HW1)
records the shared project and its Git history.
