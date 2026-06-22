# HR_Anallytics_and_Employee_attrition_Prediction
An AI-powered Employee Attrition Prediction System utilizing Random Forest to identify flight risks and uncover core turnover drivers like overtime and pay gaps. Includes full EDA, feature engineering, and high-recall evaluation metrics.
Employee Attrition Prediction System
📌 Project Overview
Replacing a talented employee is one of the most hidden and expensive costs an organization can face, often ranging from 50% to 200% of the employee's annual salary.

This project implements an end-to-end Machine Learning pipeline utilizing a Random Forest Classifier to build an HR early-warning system. The system serves a dual purpose:

Predictive Analytics: Automatically flag high-risk individuals before they submit their resignation.

Diagnostic Analytics: Pinpoint exactly why employees are leaving (e.g., compensation stagnation, burnout, commute stresses) so leadership can implement data-driven retention policies.

🛠️ Data Science Pipeline Architecture
1. Data Cleaning & Hygiene
Null-Value Audit: Checked and validated structural integrity (0 missing entries found across 1,470 employee records).

Dimensionality Reduction: Dropped zero-variance constant columns that provide no predictive value (EmployeeCount, StandardHours, Over18) along with arbitrary structural indices (EmployeeNumber).

2. Exploratory Data Analysis (EDA)
Class Imbalance: Identified a highly skewed baseline distribution (~16.1% voluntary attrition vs ~83.9% retention), prompting the use of stratified train-test splits and balanced algorithmic weights.

Workload Anomalies: Discovered that employees working OverTime have nearly a 3x higher attrition rate.

Income Valleys: Discovered severe attrition density clusters localized for workers with a MonthlyIncome below $4,000.

3. Feature Engineering (Domain-Specific Interactions)
To expand the model's decision boundaries, several complex HR-specific metrics were mathematically synthesized:

Income Per Working Year: Measures compensation fairness relative to total lifetime industry experience:

Income Per Working Year= 
TotalWorkingYears+1
MonthlyIncome
​
 
Burnout Risk Score: Captures dual-stress thresholds by combining overtime work with daily travel penalties:

Burnout Risk Score=OverTime (0 or 1)×DistanceFromHome
Promotion Stagnation Ratio: Isolates career friction by calculating how long someone has been stuck in their current role relative to company tenure:

Promotion Stagnation Ratio= 
YearsAtCompany+1
YearsSinceLastPromotion
​
 
4. Model Selection & Balanced Training
Algorithm: Random Forest Classifier (100 independent decision trees).

Imbalance Treatment: Configured with class_weight='balanced' so individual trees penalize misclassified minority "Leaver" targets more heavily.

Validation Strategy: Stratified 80/20 train-test split to strictly preserve the 16.1% attrition topology across both sets.

5. Evaluation Strategy
Because missing an employee who is about to quit (a False Negative) costs a company significantly more than briefly checking in on a loyal worker (a False Positive), this model prioritizes Recall and F1-Score over raw, misleading accuracy metrics.

📈 Core Corporate Insights (Feature Importance)
The Random Forest model decoded the workplace data to reveal the top three drivers causing employees to leave:

Monthly Income (Pay Equity): The strongest linear and non-linear anchor for long-term retention.

Burnout Risk (Overtime + Commute): High work strain directly overrides corporate loyalty.

Promotion Stagnation: Employees experiencing horizontal stagnation without vertical upward mobility hit a critical exit threshold at the 3-to-5-year mark.

🚀 How to Run the Workspace
Clone this repository:

Bash
git clone https://github.com/your-username/employee-attrition-prediction.git
Run the preprocessing and training script to evaluate the results:

Bash
python main.py
Open Detailed_Project_Documentation.html or view the presentation.html slides included in the workspace to view the visual presentation materials.
