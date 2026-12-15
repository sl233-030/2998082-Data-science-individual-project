# Analysis of liver metal concentration in otters and its surrounding environment
SWBioDTP-Year 1 taught module-Data science and machine learning
## Project description
Industrial development benefits humans. However, it has also increased contamination in freshwater systems by releasing toxic industrial contaminants, including heavy metals and metalloids, into water and the surrounding environment, hence affecting freshwater organisms.

The aim of this project is to examine the biotic factors (e.g. Age and sex) affecting metal concentration in otters and investigate whether metal concentrations in otter tissues can indicate environmental problems or provide insights into the conditions of the surrounding environment (soil pH was chosen in this project) where the otters were found dead.

## Contents
1. Annotated code.ipynb
2. Codes for downloading the data is included within the annotated code so no sample data required

## Methods used
1. Data cleaning and preparation
2. Kruskal-Wallis tests
3. Mann-Whitney U test
4. Decision tree modelling
5. Random Forest modelling

## Packages/modules required
1. pandas
2. numpy
3. seaborn
4. math
5. matplotlib
6. scipy.stats
7. scikit-learn (DecisionTreeClassifier, SimpleImputer, make_pipeline, train_test_split, plot_tree)
8. requests
9. zipfile
10. statsmodels

```
pip install statsmodels
```

## Results
The results suggest that the selected metals and modelling methods did not provide useful predictive improvement in this dataset. More factors could be included in the model or increasing sample size would be beneficial for future analysis.
