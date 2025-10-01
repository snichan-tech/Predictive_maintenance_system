# Predictive Maintenance System

## 📌 Project Overview
Frequent machine breakdowns cause major production losses in smart manufacturing plants.  
This project builds a **Predictive Maintenance System** that uses machine learning to predict machine faults in advance, helping reduce downtime and optimize operations.

## 🛠 Problem Statement
As the Lead Data Scientist in a futuristic smart manufacturing plant, the task is to design a system that predicts equipment failures before they occur. The solution must follow the **data science lifecycle**:  
- Data collection & cleaning  
- Exploratory data analysis  
- Feature engineering  
- Model building & evaluation  
- Deployment readiness  

## 🚀 Approach
1. **Data Cleaning**
   - Removed irrelevant columns (`Sensor_ID`, `Timestamp`).  
   - Handled missing values in `Fault_Type` using the mode.  
   - Removed duplicate entries.  

2. **Preprocessing**
   - Encoded categorical features using `LabelEncoder`.  
   - Applied `StandardScaler` to normalize data.  

3. **Modeling**
   - Trained a **RandomForestClassifier** to predict equipment fault types.  
   - Split dataset into training and testing sets (`train_test_split`).  

4. **Evaluation**
   - Accuracy Score  
   - Confusion Matrix  
   - Classification Report (Precision, Recall, F1-score)  

## 📊 Results
- The Random Forest model achieved strong performance in predicting machine faults.  
- Generated accuracy and classification metrics confirm the feasibility of predictive maintenance using ML.  

## 🧰 Tech Stack
- **Language:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn  

## 📂 Dataset
- Dataset used: `iot_equipment_monitoring_dataset.csv`  
- Includes sensor readings and machine status information.  
- Target variable: **Fault_Type** (represents type of equipment fault).  

## ▶️ How to Run
Clone the repo and run the notebook:
```bash
git clone <your-repo-url>
cd Predictive-Maintenance
pip install -r requirements.txt
jupyter notebook Predictive_maintenance_system.ipynb
