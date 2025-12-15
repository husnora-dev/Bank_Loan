Bank Loan Analysis & Prediction
  Project Overview

This project focuses on analyzing bank customer data and building a predictive model to determine whether a customer is likely to take a personal loan.
The analysis was performed using Python in Google Colab, and the results are aimed at helping banks improve loan targeting strategies.

  Objective

The main goals of this project were:

To explore customer demographic and financial data

To identify key factors influencing loan acceptance

To build a Logistic Regression model to predict loan uptake

To provide business insights and recommendations based on the analysis

 Dataset Description

The dataset contains customer-related information such as:

Age

Income

Education level

Credit card spending (CCAvg)

Mortgage value

CD account ownership

Online banking usage

Personal loan acceptance (target variable)

 Tools & Technologies Used

Python

Google Colab

Pandas – data manipulation

NumPy – numerical operations

Matplotlib & Seaborn – data visualization

Scikit-learn – machine learning & evaluation

  Steps Performed
1. Data Loading & Cleaning

Imported the dataset into Colab

Checked for missing values and data types

Removed unnecessary columns

Prepared data for analysis

2. Exploratory Data Analysis (EDA)

Analyzed customer demographics

Compared loan acceptance across:

Income levels

Education levels

Credit card spending

Visualized patterns using charts and plots

3. Feature Selection

Key features that showed strong influence on loan acceptance:

Income

Education

CCAvg (Credit Card Average Spending)

CD Account

These features were selected for model training.

4. Model Building

Built a Logistic Regression model

Split data into training and testing sets

Trained the model to predict personal loan acceptance

5. Model Evaluation

The model performance was evaluated using:

Accuracy

Precision

Recall

ROC-AUC Score

The model showed strong and reliable performance, indicating it can effectively identify customers likely to accept a loan.

   Key Findings & Insights

Customers with higher income are more likely to take personal loans

Education level has a significant impact on loan acceptance

Customers with higher credit card spending (CCAvg) show higher loan adoption

Ownership of a CD Account increases the probability of loan acceptance

 Business Recommendations

Based on the analysis:

Banks should target high-income and well-educated customers for personal loan campaigns

Personalized loan offers can be promoted through:

Mobile banking apps

Internet banking platforms

Digital and quick loan application processes can significantly increase loan adoption

 Conclusion

This project demonstrates how data analysis and machine learning can support better decision-making in the banking sector.
The Logistic Regression model successfully predicts loan acceptance and provides actionable insights that can help banks improve their marketing and sales strategies.
