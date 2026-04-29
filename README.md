# 📊 Customer Churn Prediction using Random Forest

This project focuses on predicting **customer churn** using machine learning techniques. The model analyzes customer data such as demographics, account details, and activity to determine whether a customer is likely to leave the service.

---

## 📌 Project Overview

Customer churn is a critical problem for businesses. Retaining existing customers is more cost-effective than acquiring new ones. This project builds a predictive model to identify customers at risk of churning.

---

## 📊 Dataset Features

- Credit Score  
- Country  
- Gender  
- Age  
- Tenure  
- Balance  
- Number of Products  
- Credit Card Status  
- Active Member Status  
- Estimated Salary  

### 🎯 Target Variable
- Churn (0 = No, 1 = Yes)

---

## 🧠 Model Used

- Random Forest Classifier

---

## ⚙️ Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 🔍 Steps Performed

1. Data loading and exploration  
2. Data cleaning (handling missing values, removing irrelevant columns)  
3. Encoding categorical variables using One-Hot Encoding  
4. Splitting dataset into training and testing sets  
5. Training Random Forest model  
6. Evaluating model using accuracy and confusion matrix  
7. Visualizing data using plots and heatmaps  
8. Analyzing feature importance  

---

## 📈 Results

- The model achieved good accuracy on the dataset  
- Important features influencing churn include:
  - Age  
  - Balance  
  - Active Member Status  
  - Number of Products  

---

## 📊 Visualizations

- Churn Distribution  
- Age vs Churn (Boxplot)  
- Balance vs Churn  
- Country-wise Churn  
- Gender-wise Churn  
- Correlation Heatmap  
- Feature Importance Plot  

---

## 🧾 Conclusion

The model successfully identifies patterns that influence customer churn. Customers with certain behavioral and financial characteristics are more likely to leave. This insight can help businesses take preventive actions to improve customer retention.

---

## 🔮 Future Improvements

- Hyperparameter tuning for better accuracy  
- Use advanced models (XGBoost, LightGBM)  
- Deploy model using Flask or FastAPI  
- Perform cross-validation  
- Use real-time streaming data  

---

## 👨‍💻 Author

**Aadarsh Shukla**  
(**Data Scientist**)🚀