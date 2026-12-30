# Retail Data Cleaning (Jupyter Notebook)

Data cleaning and exploratory inspection of a synthetic retail transaction dataset in pandas.

## Dataset Overview
- **Source:** Synthetic retail dataset on Kaggle
- **https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning?resource=download**
- **Scale:** 12,575 entries across 25 unique customers and 8 product categories (indicating repeat purchases per customer)


## 1. Key Cleaning & Inspection Steps
1. **Low-Cardinality Column Inspection:** Checked columns with fewer than 20 unique values using `.nunique()` and `.value_counts()` to inspect categorical and discrete distributions.
2. **Arithmetic Imputation on Transaction Fields:** Filled missing values using `Total Spent = Price Per Unit × Quantity` where complementary fields were available (updating `Price Per Unit` in practice while leaving `Quantity` and `Total Spent` unchanged).
3. **Group-Based Quantity Imputation:** Imputed remaining missing `Quantity` values using the median grouped by `Customer ID` and `Category`.
4. **Category-Price Item Mapping:** Filled missing `Item` names within each `Category` by matching `Price Per Unit` to the mean unit price of known items in that category.
5. **Datetime Conversion:** Cast the transaction date column to a pandas datetime type (`pd.to_datetime()`) for time-based analysis.


## 2. Exploratory Data Analysis (`notebooks/02_eda_transactions.ipynb`)
* **Time & Category Trends:** Examines monthly orders and revenue alongside category revenue versus order volume.
* **Channels, Payments & Basket Size:** Reviews payment method preferences across channels and transaction quantity distributions across units 1–10.
* **Customer Value:** Compares order volume against revenue and highlights top 5 customers by total spend and order count.
