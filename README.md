# wine-quality
its a red and white wine quality using differnent models 

### **1. Data Overview and Preprocessing**
The notebook begins by importing the `pandas` and `numpy` libraries for data manipulation. Two primary datasets are loaded from a local directory:
* **Red Wine Dataset:** `winequality-red.csv`.
* **White Wine Dataset:** `winequality-white.csv`.

The analysis primarily focuses on the White Wine dataset, which contains **4,898 entries** across 12 columns. Key characteristics of the data include:
* **Features:** The dataset includes physical and chemical attributes such as fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free and total sulfur dioxide, density, pH, sulphates, and alcohol.
* **Target Variable:** `quality` (an integer score).
* **Data Integrity:** A check for null values confirmed that the dataset is complete, with **no missing values** across any of the features.

### **2. Exploratory Data Analysis (EDA)**
The notebook uses descriptive statistics to understand the feature distributions. Some notable observations from the `df.describe()` output for the white wine dataset include:
* **Alcohol Content:** Ranges from 8.0% to 14.2%, with a mean of approximately 10.51%.
* **Residual Sugar:** Highly variable, with a minimum of 0.6 and a maximum of 65.8.
* **Quality Score:** Ranges from 3 to 9, with an average score of approximately 5.88.

### **3. Model Training and Evaluation**
The notebook evaluates three different machine learning models to predict wine quality: **Random Forest**, **XGBoost**, and **SVM**. Based on the recorded output, the models performed as follows:

| Model | Mean Squared Error (MSE) | R-squared (R2) |
| :--- | :--- | :--- |
| **Random Forest** | 0.3578 | 0.5261 |
| **XGBoost** | 0.4034 | 0.4657 |
| **SVM** | 0.6411 | 0.1509 |

#### **Summary of Performance:**
* **Random Forest** emerged as the best-performing model, achieving the lowest MSE (0.3578) and the highest R2 score (0.5261).
* **SVM** showed significantly poorer results, with a very low R2 score of 0.1509, suggesting that the default parameters or raw data may not be well-suited for this specific algorithm without further scaling or tuning. i know its due to floating number however the accuracy within 1 is 91%