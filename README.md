# DataMining_CourseProject


# Flight Delay Forecasting Using Data Mining and Machine Learning

**Course:** DSAI 4102 – Applied Data Mining  
**Institution:** College of Computing and Information Technology  
**University:** University of Doha for Science and Technology  
**Location:** Doha, Qatar  

---

## Overview

Flight delays remain a persistent challenge in the aviation industry, impacting millions of passengers and costing airlines billions annually. This project focuses on analyzing and predicting flight delays using data mining and machine learning techniques.

Using U.S. domestic flight data from the Bureau of Transportation Statistics (BTS), the project explores key delay factors through data analysis and builds classification models to predict whether a flight will be delayed.

Originally, the project aimed to predict both **flight delays** and **ticket prices**, but due to dataset limitations, the scope was refined to focus solely on **delay prediction**.

---

## Objectives

- Analyze historical flight data to identify major causes of delays  
- Build machine learning models to classify flights as:
  - Delayed
  - On-time  
- Compare performance of multiple classification algorithms  
- Extract insights to support operational decision-making in aviation  

---

## Dataset

**Source:** U.S. Department of Transportation – Bureau of Transportation Statistics  
**Dataset:** Airline Flight Delay and Cancellation Data (Aug 2019 – Aug 2023)

### Features Included:
- Flight date and number  
- Airline identifier  
- Origin and destination airports  
- Scheduled vs actual departure/arrival times  
- Delay durations and causes:
  - Weather  
  - Carrier  
  - NAS (Air Traffic Control)  
  - Security  
  - Late aircraft  
- Cancellation status and codes  
- Taxi times and wheel timestamps  

### Data Challenges:
- Large dataset (millions of records)  
- Missing values in delay-related features  
- High dimensionality after encoding  

---

## Methodology

### 1. Data Preprocessing

- **Missing Values Handling**
  - Removed rows missing critical fields (date, airline, delays)
  - Filled low-impact missing delay causes with `0`
  - Dropped columns with excessive missing data  

- **Filtering**
  - Removed rows where all delay causes were zero  

- **Feature Scaling**
  - Standardized numerical features using `StandardScaler`  

- **Encoding**
  - One-hot encoding for categorical variables:
    - Airlines  
    - Origin/Destination airports  

- **Class Imbalance Handling**
  - Used **stratified train-test split**  

---

### 2. Models Implemented

The following classification models were trained and evaluated:

- Logistic Regression  
- Decision Tree  
- Random Forest  
- Gradient Boosting  

### Evaluation Metrics:
- Accuracy  
- Precision  
- Recall  
- F1-Score  
- ROC-AUC  

---

## Results

| Model                | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---------------------|----------|----------|--------|----------|---------|
| Logistic Regression | 0.3397   | 0.3397   | 1.0000 | 0.5072   | 0.5000  |
| Decision Tree       | 0.5916   | 0.4242   | 0.5652 | 0.4846   | 0.6283  |
| Random Forest       | 0.6298   | 0.4611   | 0.5311 | 0.4936   | 0.6512  |
| Gradient Boosting   | 0.3437   | 0.3396   | 0.9869 | 0.5054   | 0.4867  |

---

## Key Findings

### Logistic Regression
- Performed poorly (ROC-AUC ≈ 0.5)
- Indicates delay patterns are **not linearly separable**

### Decision Tree
- Improved performance over linear model  
- Captured non-linear relationships  
- Prone to overfitting  

### Random Forest (Best Model)
- Achieved highest performance across all metrics  
- Reduced overfitting through ensemble learning  
- Identified key features:
  - Arrival delay  
  - Departure delay  
  - Weather delay  
  - Late aircraft delay  

### Gradient Boosting
- Underperformed unexpectedly  
- Likely affected by:
  - Class imbalance  
  - Sparse features  
  - Lack of hyperparameter tuning  

---

## Additional Data Mining Techniques

### Feature Selection
- Applied ANOVA F-test and tree-based importance  
- Top predictors:
  - Late aircraft delay  
  - NAS delay  
  - Departure delay  

### Clustering (K-Means)
Identified three main clusters:
1. Severe delays (weather & late aircraft)  
2. Moderate operational delays  
3. On-time flights  

---

## Project Scope Adjustment

### Initial Goal:
- Predict:
  - Flight delays  
  - Ticket prices  

### Issue:
No dataset contained both:
- Fare information  
- Detailed delay records  

### Attempted Merge Failed Due To:
- Temporal mismatch  
- Geographic mismatch  
- Dataset size imbalance  
- Structural incompatibility  

### Final Decision:
Focus exclusively on **flight delay prediction**

---

## Conclusion

- Flight delay prediction is inherently complex due to multiple interacting factors  
- Tree-based models outperform linear models for this task  
- Random Forest provides the most reliable predictions  
- Data mining techniques help uncover meaningful patterns despite moderate accuracy  

---

## Technologies Used

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib / Seaborn  
- Data Mining Techniques:
  - Feature Selection  
  - Clustering  

---

## Keywords

Data Mining, Machine Learning, Random Forest, Gradient Boosting, Stratified Sampling, Aviation Analytics, Classification Models, Feature Engineering, Clustering
