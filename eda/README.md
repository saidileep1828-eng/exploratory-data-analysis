# Titanic Dataset EDA

## Objective
Perform Exploratory Data Analysis (EDA) on the Titanic dataset.

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly

## Tasks Performed
1. Data Loading
2. Dataset Inspection
3. Missing Value Analysis
4. Summary Statistics
5. Median Calculation
6. Correlation Analysis
7. Histogram Visualization
8. Boxplot Visualization
9. Correlation Heatmap
10. Pairplot Visualization

## Key Findings
- Majority of passengers were between 20-40 years old.
- Fare contains several outliers.
- Passenger class significantly influenced survival.
- Some columns contain missing values.

## Conclusion
EDA helps understand patterns, trends, and relationships before building machine learning models.

## Interview Questions and Answers
1. What is the purpose of EDA?
   - EDA is used to understand data, identify patterns, detect anomalies, and prepare data for modeling.
2. How do boxplots help in understanding a dataset?
   - Boxplots show median, quartiles, spread, and outliers.
3. What is correlation and why is it useful?
   - Correlation measures the relationship between two variables. It is useful for understanding how features move together.
4. How do you detect skewness in data?
   - Using histograms, boxplots, and the skewness function such as `df['Age'].skew()`.
5. What is multicollinearity?
   - Multicollinearity occurs when independent variables are highly correlated with each other.
6. What tools do you use for EDA?
   - Pandas, NumPy, Matplotlib, Seaborn, Plotly.
7. Can you explain a time when EDA helped you find a problem?
   - EDA can reveal missing values, duplicate records, outliers, and incorrect data types before model training.
8. What is the role of visualization in ML?
   - Visualization helps understand patterns, detect anomalies, select features, and communicate insights.

## Notes
- Save the Titanic dataset as `titanic.csv` in the same folder as `eda_titanic.py`.
- Run the analysis with `python eda_titanic.py`.
