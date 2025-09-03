# **Credit\_Risk\_Analysis** 💳🤖

This project predicts loan defaults using ML models (🌲 Random Forest, ⚡ SVC, 📈 Logistic Regression). Includes 🧹 data preprocessing, 🎯 model training, ✅ evaluation, and 📊 visualization to help assess credit risk and support better lending decisions.

---

**📌 PROJECT OVERVIEW**


This project predicts whether a customer will default on a bank loan 💰 based on their personal and financial information. We explore multiple machine learning models, including 🌲 Random Forest, ⚡ Support Vector Classifier (SVC), and 📈 Logistic Regression, to identify which model performs best.

---

**📂 Dataset**


* **Source**: Your dataset (e.g., bankloans.csv) 📄
* **Number of records**: 1150 records 🔢
* **Features include**: age 👤, income 💵, loan amount 💳, credit history 📜, etc.
* **Target variable**: default (1 = default ❌, 0 = no default ✅)

---

**🎯 PROJECT GOALS**


* 🔍 Predict loan defaults accurately.
* ⚖️ Compare multiple machine learning models.
* 🛡️ Identify risky borrowers to reduce the bank’s financial risk.
* 📊 Visualize model performance with confusion matrices.

---

**🛠️ METHODOLOGY**

**1. 🧹 Data Cleaning**

* Checked for missing values in `default` column.
* Dropped rows with missing target values.

**2. 🔑 Feature Selection**

* **Features (X)** = all columns except `default`.
* **Target (y)** = `default`.

**3. ✂️ Data Splitting**

* Split dataset into training (80%) and testing (20%) sets.

**4. ⚖️ Feature Scaling**

* Standardized numerical features to bring them to a similar scale.

**5. 🤖 Machine Learning Models**

* **🌲 Random Forest:** Ensemble of 200 decision trees.
* **⚡ SVC:** Support Vector Classifier with hyperparameter tuning using GridSearchCV.
* **📈 Logistic Regression:** Simple model to predict probability of default.

**6. 📏 Evaluation**

* ✅ Accuracy score on test data.
* 🔟 10-fold cross-validation for Random Forest and SVC.
* 🔢 Confusion matrix to visualize correct and incorrect predictions.

---

**📊 Results**

* 🌲 Random Forest test accuracy: **0.79**
* 🌲 Random Forest CV mean accuracy: **0.78**
* ⚡ SVC test accuracy: **0.81**
* ⚡ Optimized SVC test accuracy: **0.84**
* 📈 Logistic Regression test accuracy: **0.86**

---

**📉 PLOT OF AGE AGAINST INCOME** <img width="1625" height="837" alt="image" src="https://github.com/user-attachments/assets/71d96f73-776a-4bb0-b5ce-e651df8d4dbd" />

**📉 PLOT OF AGE AGAINST DEBT-TO-INCOME RATIO** <img width="1616" height="833" alt="image" src="https://github.com/user-attachments/assets/2c8de4ef-c784-40cb-a44c-32527eb7a8ba" />

**🔥 HEATMAP** <img width="1427" height="813" alt="image" src="https://github.com/user-attachments/assets/b855e384-8874-4b82-8a0a-42454d6e75d3" />

---

**🔍 INSIGHTS**

* 📈 Logistic Regression is the top performer (0.86 accuracy), likely due to the linear nature of financial risk factors.
* ⚡ SVC improved with tuning but lagged behind LR.
* 🌲 RF underperformed, possibly due to small dataset or not tuning params.
* Overall accuracies (0.79–0.86) are good but not exceptional; recommend adding ROC-AUC.
* Debt-related features are key drivers of default risk.

---

**🏦 BUSINESS INSIGHTS FOR BANK LOANS**

**1. Risk Segmentation and Personalized Lending Strategies** 🎯

* Features like **debtinc** and **creddebt** are strong predictors of default.
* Logistic Regression coefficients likely show debtinc as the top positive contributor.
* **Business Application:** Segment customers into low/medium/high-risk tiers for lending strategies.

**2. Early Warning and Intervention to Minimize Losses** ⏰

* Confusion matrix shows strong TNs but some missed defaults.
* Accuracy of 86% implies \~14% error rate.
* **Business Application:** Monitor accounts with rising risk and send reminders or restructure loans.

**3. Portfolio Optimization and Revenue Growth** 📈💰

* Models show debt metrics dominate risk.
* **Business Application:** Balance loan portfolios, limit risky groups, upsell safe ones, and dynamically adjust interest rates.

**4. Compliance, Explainability, and Ethical Lending** ⚖️

* Logistic Regression’s interpretability makes it compliant with regulations.
* **Business Application:** Use model explanations for regulatory reports and ensure fair lending practices.

---

**✨ OPTIONAL IMPROVEMENTS**

* ➕ Add more features like employment history or past loan performance.
* ⚡ Try advanced models like XGBoost or Neural Networks.
* 📉 Handle imbalanced data if defaults are rare.

