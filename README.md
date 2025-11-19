# 🛠️ Hardware Cost Analysis & Cost Driver Identification

This project analyzes hardware manufacturing cost data and uses machine learning to:
- Predict total manufacturing cost  
- Identify the most influential cost drivers  
- Provide insights for cost optimization and engineering decision support  

This is a real-world style project suitable for data science and machine learning roles, especially in hardware, manufacturing, supply-chain, or analytics-driven companies.

---

## 📊 Project Overview

### **Objective**
To analyze hardware manufacturing datasets containing:
- Material cost  
- Labor cost  
- Overhead cost  
- Production details
and build ML models to:
1. Predict total manufacturing cost  
2. Identify the major cost drivers  

### **Tools Used**
- Python  
- Pandas  
- NumPy  
- Matplotlib / Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## 🧹 Data Preprocessing

Major steps:
- Convert `Date` into datetime and extract useful features  
- Create the target column:
      total_cost = material_cost + labor_cost + overhead_cost
- Handle categorical features using OneHotEncoder  
- Standardize numerical features  

---

## 🤖 Machine Learning Models

Three regression models were trained:
- **Linear Regression**
- **Ridge Regression** (L2 Regularization)
- **Lasso Regression** (L1 Regularization — also identifies key cost drivers)

### **Best Performance**
- Linear Regression achieved **R² ≈ 93.84%**

---

## 🔍 Key Findings

### **1️⃣ Major Cost Driver Identified**
Lasso Regression revealed that:

➡ **Material Cost (raw_materials_cost)**  
is the **strongest cost driver** impacting total manufacturing cost.

### **2️⃣ Other Insights**
- Overhead and labor cost contribute but less strongly  
- Extracted date features show minor seasonal variation  
- Strong correlation exists among production-related attributes  

---

## 📈 Visualizations Included
- Cost component boxplots  
- Correlation heatmap  
- Feature importance ranking  
- Model performance metrics  

---

## 🧠 Conclusion

- The ML model accurately predicts manufacturing cost with high precision (93.8% R²)  
- Material cost dominates total cost — optimization here provides maximum savings  
- Project demonstrates practical cost engineering and analytical skills  
- Ideal for roles in **Data Science**, **ML Engineering**, **Supply Chain Analytics**, and **Manufacturing Analytics**

---

## 🚀 Future Improvements
- Add more advanced models (Random Forest, XGBoost)
- Deploy the model using Flask/FastAPI  
- Add dashboard using Streamlit or Power BI  
- Integrate real-time data sources  

---

## 👩‍💻 Author
**Harika Desu**  
Aspiring Machine Learning Engineer & Data Scientist  
Master’s student in Management Science with Data Science Emphasis  
Faulkner University  

---

## ⭐ If you like this project, give it a star!
