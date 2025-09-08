# 🏠 Boston Housing Analysis  

## 📌 Project Overview  
This project analyzes the **Boston Housing dataset** to understand which features influence house prices.  
It follows the steps required in the project PDF: **EDA → PCA → Scatter Plots → Feature Selection** (no model training).  

---

## ✅ What’s Included  
- Exploratory Data Analysis (univariate & bivariate)  
- Interactive visualizations (Plotly) + Matplotlib/Seaborn  
- Outlier handling (removed in target `PRICE`)  
- Feature scaling (StandardScaler)  
- PCA (explained variance + 2D scatter)  
- Feature selection (correlation with target + feature importance)  

---

## 📂 Files in this Repository  
- `Boston_Housing_EDA.ipynb` → Main Jupyter Notebook with the full analysis  
- `boston.csv` → Cleaned dataset used in the notebook  
- `requirements.txt` → Python libraries to install  

---

## 🚀 How to Run  

```bash
# Clone this repository
git clone https://github.com/Shwetanshi28/Boston-Housing-Analysis.git
cd Boston-Housing-Analysis

# Install dependencies
pip install -r requirements.txt

# Open the Jupyter Notebook
jupyter notebook Boston_Housing_EDA.ipynb

## 📜 License

This project is licensed under the MIT License. 
