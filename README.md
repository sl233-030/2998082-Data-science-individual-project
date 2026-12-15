# Investigating biotic factors associated with metal concentration in the Eurasian otter and predictors of surrounding soil pH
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

## How to run the code
1. Download the project repository
2. Unzip and extract .ipynb file
3. Ensure python in downloaded in the environment
4. Install the required packages and modules (see Section 2).
5. Open the project folder in your preferred Python environment
6. Run the Python script or execute the notebook cells in order.



## Results
The results suggest that the selected metals and modelling methods did not provide useful predictive improvement in this dataset. More factors could be included in the model or increasing sample size would be beneficial for future analysis.

## Example Output
**1. Figures for the distribution of the data categorised by age class and sex**

<img width="245.5" height="500" alt="image" src="https://github.com/user-attachments/assets/b919b482-ffd0-4f2d-90b0-74ed7c564c1f" /> <img width="234.5" height="191.5" alt="image" src="https://github.com/user-attachments/assets/18cdec57-6e1b-436b-9c4b-dbbdc28c8c39" />

**2. The output table of the Kruskal-Wallis test in all metals**

<img width="557" height="86" alt="image" src="https://github.com/user-attachments/assets/cddfc971-d791-4970-9b57-348859e065da" />



**3. The first three rows of the output table of the Mann-Whitney U test in all metals**

<img width="694" height="87" alt="image" src="https://github.com/user-attachments/assets/cffa1007-e3f9-40d6-8ade-ec268996f446" />


**4. The decision tree model predicting soil pH using liver concentrations of 12 metals**

<img width="885" height="508" alt="image" src="https://github.com/user-attachments/assets/5ce8e5be-7650-43f8-9a12-47f350cd4013" />



