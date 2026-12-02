# Heart Disease Analysis

## About the Project

This was a case study project I did as part of my data analytics learning at Jobaaj. I played the role of a data analyst at a healthcare company and had to find out which factors are linked to heart disease and what can be done to prevent it.

## Requirements

* Clean the data (missing values, data types, outliers and normalization)
* Answer 25 basic, medium and advanced questions
* Find the key risk factors using correlation, tests and charts
* Build a logistic regression model and suggest preventive measures

## Dataset

I used the [Kaggle Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset). It has 1025 rows and 14 columns like age, sex, chest pain type, blood pressure, cholesterol, max heart rate and the target (heart disease or not).

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy and Scikit learn

## Process

I started with cleaning the data. The first surprise was that 723 rows were duplicates, so only 302 patients were actually left. I also found some invalid values in ca and thal, which I treated as missing and filled with the most common value. There were 20 outliers, but I kept them since they looked like real patient readings. ca and thal became float after filling the missing values, so I changed them back to int, and I scaled the clinical columns with StandardScaler in a separate copy.

After that I answered the 25 questions using averages, crosstabs, correlations and charts, ran a t test to compare blood pressure between males and females, and finally built a logistic regression model.

## Insights

* Major vessels, chest pain type, exercise induced angina, oldpeak, max heart rate and thalassemia are most linked to heart disease
* Cholesterol, blood pressure and blood sugar only show a weak link
* 75% of women have heart disease compared to 45% of men
* Average blood pressure and cholesterol are both above the healthy level
* There is no significant difference in blood pressure between males and females (p value 0.34)
* The model got 85.2% accuracy and a ROC AUC of 0.906

Some results confused me at first because they go against what is expected medically. After reading about the dataset, I found that the target might be reversed in this version, so those results should be taken with caution.

## Recommendations

* Heart health programs should not focus only on men
* Regular blood pressure and cholesterol checks would help most patients here
* The target coding should be checked against the original dataset
* With more data, I would like to try other models like Random Forest with cross validation

## What I Learned

This project showed me how important data cleaning is. If I had not removed the duplicates, all my numbers would have been wrong. I also learned to question results that do not make sense instead of just reporting them.

## Files

* `heart.csv` : dataset
* Notebook : full analysis with code, charts and insights
* `images` : charts saved from the notebook
