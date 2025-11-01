# Amazon-Sales-Data-Cleaning-Feature-Engineering
Cleaned and preprocessed Amazon sales dataset by extracting numerical values from prices, ratings, and purchase counts, handling missing values, converting dates, and encoding categorical features for analysis and Modeling.
# 📊 Amazon Product Sales Data Cleaning Project

## 📝 Overview

This project focuses on cleaning and transforming a raw, unorganized dataset containing Amazon product sales information. The goal is to convert messy, string-based data into a structured, numerical format suitable for exploratory data analysis (EDA) and predictive modeling.

## 💾 Dataset Details

* **File:** `amazon_products_sales_data_uncleaned.csv`
* **Source:** Raw scraped data from Amazon product listings.
* **Size:** 42,675 rows and 16 columns.

## 🧰 Tools and Libraries

* **Python**
* **Pandas:** For data manipulation and cleaning.
* **NumPy:** For handling missing values (`np.nan`).
* **Re (Regular Expressions):** For complex string extraction.

## 🧼 Data Cleaning Steps

The data required extensive cleaning, primarily focused on converting columns containing currency symbols, text, and descriptive qualifiers into usable numerical types.

### 1. Initial Assessment

| Column | Non-Null Count | Data Type | Missing Values | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `title` | 42675 | `object` | 0 | **No cleaning needed.** |
| `rating` | 41651 | `object` | 1024 | Contains descriptive text (e.g., "4.6 out of 5 stars"). |
| `number_of_reviews` | 41651 | `object` | 1024 | Contains commas (e.g., "2,457"). |
| `bought_in_last_month` | 39458 | `object` | 3217 | Contains descriptive text and 'K' for thousands (e.g., "6K+ bought in past month"). |
| `current/discounted_price` | 30926 | `object` | 11749 | Primary price column; contains many missing values. |
| `price_on_variant` | 42675 | `object` | 0 | Contains auxiliary price data, used for imputing missing values. |
| `listed_price` | 42675 | `object` | 0 | Contains currency symbol and text like "No Discount". |

### 2. Price Columns Cleaning (`current/discounted_price` & `listed_price`)

The primary objective was to consolidate the product price into a single numeric column.

* **Imputation from `price_on_variant`**: Extracted dollar values from the `price_on_variant` column (e.g., `basic variant price: $162.24`) and used them to fill missing values in `current/discounted_price`.
* **`current/discounted_price`**: Stripped non-numeric characters (like `$`, `,`) and converted the column to **`float64`**.
* **`listed_price`**: Replaced the text `"No Discount"` with `np.nan`, stripped the dollar sign (`$`), and converted the column to **`float64`**.

### 3. Rating and Reviews Cleaning (Next Logical Step)

The next steps in the pipeline are to clean the rating and review counts.

* **`rating`**:
    * **Action:** Used string manipulation to remove the redundant text `" out of 5 stars"`.
    * **Transformation:** Converted the column to **`float64`**.
* **`number_of_reviews`**:
    * **Action:** Used string replacement to remove commas (`,`).
    * **Transformation:** Converted the column to **`int64`**.

### 4. Sales Quantity Cleaning (Next Logical Step)

To quantify sales volume, the `bought_in_last_month` column needs cleaning.

* **`bought_in_last_month`**:
    * **Action:** Created a cleaning function to extract the numerical value. This function handles the "K" notation (e.g., "10K+" is converted to 10000) and removes the descriptive text.
    * **Transformation:** Converted the column to **`int64`** (representing the minimum estimated number of units sold).

## ⏭️ Next Steps

1.  **Feature Engineering**: Calculate the **Discount Percentage** using the cleaned `current/discounted_price` and `listed_price`.
2.  **Categorical Cleanup**: Simplify the `is_couponed` and `sustainability_badges` columns.
3.  **Exploratory Data Analysis (EDA)**: Analyze correlations, top-selling products, and the impact of ratings/price on sales.
