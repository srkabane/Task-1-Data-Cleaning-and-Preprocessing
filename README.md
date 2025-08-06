# Data Cleaning and Preprocessing Task

## 📌 Objective

To clean and preprocess the raw dataset `marketing_campaign.csv` by handling missing values, removing duplicates, standardizing formats, and preparing the data for further analysis or modeling.

---

## 🧰 Tools Used

- Python
- Pandas
- Jupyter Notebook

---

## 📁 Dataset

**File Name:** `marketing_campaign.csv`  
**Format:** Tab-separated values (TSV)

---

## 🧼 Data Cleaning Steps

1. **Loaded Dataset with Correct Delimiter**
   - Used `delimiter="\t"` to parse tab-separated values properly.

2. **Handled Missing Values**
   - Identified using `.isnull().sum()`.
   - Dropped rows with any missing values using `dropna()`.

3. **Removed Duplicates**
   - Removed duplicate rows using `drop_duplicates()`.

4. **Standardized Text Columns**
   - Converted `Education` and `Marital_Status` to lowercase and removed leading/trailing whitespaces.

5. **Converted Date Formats**
   - Converted `Dt_Customer` column to datetime using the format `%d-%m-%Y`.

6. **Renamed Columns**
   - Renamed all columns to lowercase and replaced spaces with underscores for uniformity.

7. **Fixed Data Types**
   - Converted `Income` to float using `pd.to_numeric()`.
   - Ensured `Year_Birth` is of type `int`.

8. **Exported Cleaned Data**
   - Saved as `cleaned_marketing_campaign.csv`.

---

## ✅ Summary of Changes

- Removed duplicates ✔️  
- Dropped rows with missing values ✔️  
- Standardized text values (`education`, `marital_status`) ✔️  
- Converted date formats (`Dt_Customer`) ✔️  
- Renamed column headers ✔️  
- Fixed data types for `income`, `year_birth` ✔️  

---

## 📂 Output Files

- `cleaned_marketing_campaign.csv`: Final cleaned dataset
- `data_cleaning.ipynb`: Jupyter Notebook with cleaning code
- `README.md`: This documentation

---

## 🚀 How to Run

1. Open the Jupyter Notebook.
2. Run the code cells in order.
3. Make sure the raw dataset is placed in the correct path.
4. The cleaned dataset will be saved in the same directory.

---

## 📞 Contact

For questions or suggestions, feel free to reach out.

---

