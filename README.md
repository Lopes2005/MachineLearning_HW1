# Breast Cancer Classification with Decision Trees

This Machine Learning coursework at Instituto Superior Técnico explores
decision-tree classification on the included breast cancer dataset. The
notebook ranks input features with an ANOVA F-test, compares decision trees
on a stratified split, and uses TreeSHAP to explain model predictions.

## Run the notebook

Use Python 3.12. From the repository root:

~~~sh
python -m venv .venv
. .venv/bin/activate
python -m pip install pandas numpy scikit-learn matplotlib shap jupyterlab
python -m jupyterlab G045_notebook.ipynb
~~~

Run the cells in order. The notebook reads breast_cancer.csv from its working
directory.

## Evaluation scope

The exercise filters features before splitting the data and chooses a tree
using test-set accuracy. The resulting scores describe the coursework
experiment. An independent estimate would require feature selection and model
selection inside the training folds and a final untouched test set.

The repository retains the original group's attribution and Git history.
