# Hospital Data Analytics (Final Project - Group 4)

This project analyzes hospital stay data to understand factors that influence hospital mortality. Through exploratory data analysis and machine learning, this notebook extracts valuable insights that can help healthcare professionals formulate better patient care plans.

## Dataset Description
The dataset contains 91,713 records, each representing a single patient's information during their stay in a healthcare unit. There are 85 columns containing patient demographics, vital signs, Apache scores (acute physiology score + age points + chronic health points), and pre-existing conditions.
The target variable is `hospital_death`, which indicates whether the patient died during this hospitalization.

## Exploratory Data Analysis (EDA)
Some key findings from the EDA include:
- An overall mortality rate of approximately 8.3%.
- A higher mortality rate in males (approx. 11.92% higher) compared to females.
- Maximum deaths observed in the Senior Adult group.
- The most commonly observed disease in the dataset is Diabetes.
- Cardiovascular issues are the most common Apache diagnosis.
- The dataset primarily consists of Caucasian patients.

## Technologies & Libraries Used
- **Python** (core language)
- **Pandas** & **NumPy** (data manipulation and numerical operations)
- **Seaborn** & **Matplotlib** (data visualization)
- **scikit-learn** (machine learning models and evaluation metrics)
- **pydotplus** (decision tree visualization)

## Machine Learning Models Evaluated
The project employs and evaluates multiple machine learning algorithms for predictive and segmentation purposes:
1. **Regression:** Logistic Regression is used to model binary outcomes, identifying that conditions like leukemia, lymphoma, cirrhosis, and immunosuppression positively impact mortality likelihood, while diabetes mellitus negatively impacts it.
2. **Classification:** Various models were trained and compared, including:
   - Random Forest Classifier (highlighted as a primary model)
   - Decision Tree Classifier
   - Gaussian Naive Bayes
   - Multi-layer Perceptron (MLP) Classifier
   - Bagging Classifier
   - K-Nearest Neighbors (KNN) Classifier
   - AdaBoost Classifier
   - Support Vector Machine (SVC)
3. **Clustering:** K-Means clustering segments ICU patients based on age, specific diseases, and hospital death. Findings show that younger patients have a higher probability of survival and a lower likelihood of developing severe complications (like diabetes or leukemia).

## Findings & Managerial Insights

### Finding 1: BMI and Mortality Risk
A person with a lower than average BMI is at a higher risk of dying from a majority of diseases than a person with an alarmingly high BMI.
- **Managerial Insight:** Contrary to the usual belief that only high BMI is a concern, low BMI also poses significant risks. Designing targeted interventions and nutritional education programs to improve BMI for all patients is crucial. Patients with a lower BMI should be continuously assessed to detect diseases at an early stage.

### Finding 2: Cardiovascular Complications
75.023% of people with cardiovascular complications experienced fatal instances characterized by a heart rate higher than 100 and a respiration rate that dropped below 12.
- **Managerial Insight:** Immediate intervention strategies are critical. Healthcare managers should prioritize the implementation of early warning systems and continuous monitoring for these patients. Training healthcare professionals, patients, and families to detect early signs of distress is essential.

### Finding 3: Vital Signs vs. Motor Apache Score
Even for a person with a strong motor Apache score, if systolic blood pressure, oxygen levels, and heart rate are low, the individual has a high chance of dying.
- **Managerial Insight:** Care plans must be individualized. While the motor Apache score provides insight into motor function, prioritizing interventions based on vital signs (systolic blood pressure, oxygen levels, heart rates) ensures a more tailored and effective approach to patient care.

### Finding 4: Elective Surgery and Disease Severity
When grouping by the Apache 3J body system, it was observed that among individuals who underwent elective surgery, those with lower disease severity exhibited a higher mortality rate compared to those with high disease severity.
- **Managerial Insight:** Thorough preoperative evaluations should go beyond simple disease severity. Robust post-operative surveillance systems are required to monitor patients closely during recovery. Healthcare professionals should consider comorbidities, overall health status, and functional capacity to identify subtle vulnerabilities not captured by the Apache 3J body system.