
# 🧹 Customer Segmentation - Data Cleaning and Preprocessing

This project focuses on cleaning and preprocessing a real-world customer dataset to make it ready for analysis. The dataset used is the [Customer Segmentation Dataset from Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python).

---

## 📝 Project Objective

To clean and prepare a raw dataset by addressing common data quality issues such as:

- Missing values
- Duplicate records
- Inconsistent text formatting
- Unclear column names
- Incorrect data types

---

## 📂 Dataset Description

The dataset contains demographic and spending behavior data of mall customers, including:

- `CustomerID`
- `Gender`
- `Age`
- `Annual Income (k$)`
- `Spending Score (1-100)`

---

## ⚙️ Tools Used

- **Python 3**
- **Pandas**
- **Jupyter Notebook**

---

## ✅ Cleaning Steps Performed

1. **Loaded the Dataset**  
   Imported `Mall_Customers.csv` using `pandas.read_csv()`.

2. **Handled Missing Values**  
   Checked for missing values with `.isnull().sum()` and removed any rows containing nulls using `.dropna()`.

3. **Removed Duplicates**  
   Identified and removed duplicate records using `.drop_duplicates()`.

4. **Standardized Text Columns**  
   - Converted the `Gender` column to lowercase.
   - Removed leading/trailing spaces from text data.

5. **Renamed Columns**  
   Changed column names to a clean, uniform format (lowercase with underscores).

6. **Fixed Data Types**  
   Converted columns like `age`, `annual_income_(k$)`, and `spending_score_(1-100)` to `int` type for consistency.

7. **Exported the Cleaned Dataset**  
   Saved the cleaned version as `Mall_Customers_Cleaned.csv`.








