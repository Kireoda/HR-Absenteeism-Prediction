# HR Absenteeism Prediction

## Project Overview

This project analysed employee absenteeism data using data preparation, exploratory analysis, feature engineering and predictive modelling. The response variable was absenteeism time in hours.

The project was completed for Continuous Assessment 2 of the Data Science module at Dundalk Institute of Technology.

## Business Problem

Employee absenteeism can lead to understaffing, increased workloads and reduced productivity. This project investigated the factors recorded in the dataset and assessed whether absenteeism hours could be predicted using available employee and work-related information.

## Dataset

**Source:** [UCI Absenteeism at Work dataset](https://archive.ics.uci.edu/dataset/445/absenteeism+at+work)

The dataset contains 740 records from a courier company in Brazil. The records cover the period from July 2007 to July 2010 and contain 21 variables, including employee information, working conditions, reasons for absence and absenteeism time.

The original dataset was preserved. The 34 additional duplicate records were retained because the data does not contain an exact absence date or a unique absence-event identifier. Identical rows could therefore represent separate absence events for the same employee.

The target variable was **Absenteeism time in hours**.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

```text
HR-Absenteeism-Prediction/
├── data/
│   ├── Absenteeism_at_work.csv
│   ├── dataProject.csv
│   └── prepared_model_data.csv
├── docs/
│   └── Attribute Information.docx
├── notebooks/
│   ├── Anastasija_Raivis_Project.ipynb
│   └── DataAnalysis.ipynb
├── DataAnalysis.html
├── .gitignore
├── README.md
└── requirements.txt
```

## Data Analytics Lifecycle

1. Business Understanding
2. Data Collection
3. Data Cleaning and Preparation
4. Exploratory Data Analysis
5. Feature Engineering
6. Predictive Modelling and Evaluation
7. Findings and Recommendations

## Data Preparation

The data preparation notebook checked the structure, data types, duplicate records, unusual values and potential outliers. The 34 identical records were retained. The cleaned dataset contains 740 rows and 21 columns and was saved as `data/dataProject.csv`.

The original employee ID was kept for employee-grouped validation but was not used as a predictor. The response variable and ID were also excluded from the explanatory variables used by the models.

## Predictive Modelling

The models compared were:

- Mean DummyRegressor baseline
- Median DummyRegressor baseline
- Linear Regression
- Decision Tree Regression
- Random Forest Regression
- MLPRegressor

Categorical variables were encoded inside scikit-learn pipelines. Numerical variables were scaled for the neural network. This meant that preprocessing was fitted within the training part of each validation fold.

Because employees have repeated records, the main evaluation used an approximately 80/20 employee-grouped train-test split and five-fold GroupKFold cross-validation. This tested how well the models could predict absence hours for employees not encountered during training. The same grouped folds were used for every model.

## Results

The grouped cross-validation results were:

| Model | Mean MAE (hours) | Mean RMSE (hours) | Mean R² |
|---|---:|---:|---:|
| Median DummyRegressor | 4.812 | 11.832 | -0.108 |
| MLPRegressor `(32,)` | 5.375 | 11.361 | -0.026 |
| Mean DummyRegressor | 5.455 | 11.448 | -0.040 |
| Random Forest Regression | 6.264 | 11.958 | -0.174 |
| Decision Tree Regression | 7.409 | 15.031 | -1.354 |
| Linear Regression | 8.470 | 13.420 | -0.612 |

The median DummyRegressor was the best overall model because it had the lowest grouped-CV MAE. The original `(32,)` MLPRegressor was the best trained model in the main comparison, but it did not outperform the median baseline on MAE.

The test results for the original `(32,)` MLPRegressor were:

- MAE: 8.699 hours
- RMSE: 17.738 hours
- R²: 0.067

A separate CV-only neural-network comparison found that `(16,)` had the lowest grouped-CV MAE at 5.124 hours. The `(32,)` MLP test evaluation had already been recorded before this additional comparison, so those test results were not replaced or retuned.

## Findings and Recommendations

Most recorded absences were short, with a median duration of 3 hours. Medical consultations, dental consultations and physiotherapy were common reasons for absence. Most numerical variables had weak correlations with absenteeism hours, so these relationships should not be treated as causes of absence.

The median baseline performed better than every trained model during grouped cross-validation. The current models should therefore not be used for individual absence-hour predictions. The results can still support general workforce planning, such as considering common absence patterns and allowing for occasional longer absences when planning staffing and workloads.

The project also shows the importance of keeping accurate absence records and collecting information that can support future analysis. In particular, the lack of an exact absence date limits time-based validation.

## Interpretation and Limitations

The target was strongly right-skewed. The mean absenteeism time was 6.92 hours, the median was 3 hours and the maximum was 120 hours. The long absences had a large effect on RMSE and R².

The median baseline performed better on MAE because predicting the median is a strong simple approach when the target is skewed. The results suggest that the selected predictors did not provide enough information for the trained models to beat the median baseline. This result alone does not identify one definite cause of the poor performance.

The grouped validation tested whether the models could predict absence hours for employees not encountered during training. There were 36 employee groups, so results varied between folds. An ordinary random-split comparison was included as a secondary check, but it may be optimistic because the same employee can appear in both fitting and validation folds.

The current models are not reliable enough for individual absence-hours predictions. The dataset does not contain an exact absence date, and the availability of workload and hit-target information at the intended prediction time is uncertain. MLPRegressor early stopping also creates an internal validation split without employee-group information.

## How to Run

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `notebooks/Anastasija_Raivis_Project.ipynb` and run its cells in order to complete data collection and preparation.
5. Open `notebooks/DataAnalysis.ipynb` and run its cells in order to complete the exploratory analysis, feature engineering and predictive modelling stages.

## Authors

- Anastasija Bernsteine
- Raivis Krumins

## Module

Data Science – CA2  
Dundalk Institute of Technology

## References

UCI Machine Learning Repository (2012) *Absenteeism at Work*. Available at: https://archive.ics.uci.edu/dataset/445/absenteeism (Accessed: 27 November 2026).

Pandas (n.d.) *Pandas documentation*. Available at: https://pandas.pydata.org/docs/ (Accessed: 27 November 2026).

NumPy (n.d.) *NumPy documentation*. Available at: https://numpy.org/doc/ (Accessed: 27 November 2026).

Matplotlib (n.d.) *Matplotlib documentation*. Available at: https://matplotlib.org/stable/ (Accessed: 27 November 2026).

Seaborn (n.d.) *Seaborn documentation*. Available at: https://seaborn.pydata.org/ (Accessed: 27 November 2026).

Scikit-learn (n.d.) *Scikit-learn documentation*. Available at: https://scikit-learn.org/stable/ (Accessed: 27 November 2026).

Data School (2015) *Data science in Python: pandas, seaborn, scikit-learn* [YouTube video]. Available at: https://www.youtube.com/watch?v=3ZWuPVWq7p4 (Accessed: 27 November 2026).
