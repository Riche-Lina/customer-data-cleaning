# Customer Data Cleaning with Python & Pandas

## 📋 Project Overview

This project focuses on cleaning and validating a messy customer dataset using **Python and Pandas**.

The dataset simulates real-world customer data containing common data quality problems such as missing values, inconsistent formatting, invalid email addresses, inconsistent phone numbers, multiple date formats, spelling variations, and non-standardized categorical values.

The goal of this project is to transform the raw customer data into a cleaner, more consistent, and analysis-ready dataset while documenting the data cleaning and validation process.

This is my **first Data Analyst portfolio project**, demonstrating practical skills in data cleaning, data validation, and data preparation using Python.

---

## 🎯 Objectives

The main objectives of this project were to:

* Inspect the structure and quality of the raw dataset.
* Identify missing values and inconsistent data.
* Remove completely empty rows.
* Clean and validate customer IDs.
* Standardize first and last names.
* Clean and validate email addresses.
* Standardize phone numbers.
* Standardize country names.
* Standardize city names.
* Standardize gender values.
* Standardize customer account status.
* Clean and normalize notes.
* Parse and validate birth dates.
* Parse and validate registration dates.
* Clean address values.
* Handle missing values appropriately.
* Check for duplicate records and duplicate values.
* Perform final data quality checks.
* Export the cleaned dataset for future analysis.

---

## 📊 Dataset Description

The dataset contains **538 original customer records** and the following columns:

| Column              | Description                                 |
| ------------------- | ------------------------------------------- |
| `customer_id`       | Unique identifier assigned to each customer |
| `first_name`        | Customer's first name                       |
| `last_name`         | Customer's last name                        |
| `email`             | Customer's email address                    |
| `phone`             | Customer's phone number                     |
| `gender`            | Customer's gender                           |
| `birth_date`        | Customer's date of birth                    |
| `registration_date` | Customer registration date                  |
| `country`           | Customer's country                          |
| `city`              | Customer's city                             |
| `address`           | Customer's address                          |
| `is_active`         | Customer account status                     |
| `notes`             | Additional customer notes                   |

---

## 🧹 Data Cleaning Process

### 1. Initial Data Inspection

The dataset was first inspected to understand its structure and identify data quality issues.

The inspection included:

* Checking the number of rows and columns.
* Reviewing column data types.
* Checking missing values.
* Inspecting unique values.
* Reviewing value distributions.
* Checking for duplicate records.
* Identifying inconsistent formats.
* Removing completely empty rows.

---

### 2. Customer ID Cleaning

The `customer_id` column was converted to an integer data type.

The dataset was checked for duplicate customer IDs to ensure that each customer identifier remained unique.

---

### 3. First and Last Name Cleaning

The `first_name` and `last_name` columns were standardized by:

* Removing leading and trailing whitespace.
* Collapsing multiple spaces.
* Standardizing capitalization using title case.
* Checking for unusual characters.

Repeated names were not considered duplicate customers because different customers can naturally have the same first or last name.

---

### 4. Email Address Cleaning and Validation

Email addresses were cleaned and validated using Python and regular expressions.

The process included:

* Removing leading and trailing whitespace.
* Converting email addresses to lowercase.
* Identifying missing values.
* Validating email structure using a regular expression.
* Replacing invalid email addresses with missing values.
* Creating an `email_valid` validation indicator.

Email duplicates were inspected but not automatically removed because the same email address may potentially be shared by multiple customers.

---

### 5. Country Standardization

Country values contained spelling variations and inconsistent representations.

The cleaning process included:

* Removing unnecessary characters.
* Removing leading and trailing whitespace.
* Standardizing capitalization.
* Mapping known variations to consistent country names.

Examples included:

* `algeria`, `algerie`, `dz` → `Algeria`
* `egypt`, `egpyt` → `Egypt`
* `germany`, `germny`, `deutschland` → `Germany`
* `usa`, `us` → `United States`
* `uk`, `england`, `britain` → `United Kingdom`
* `uae`, `emirates` → `United Arab Emirates`

This reduced inconsistencies and made country values more suitable for analysis.

---

### 6. Phone Number Cleaning

Phone numbers contained different formats, lengths, and some invalid text values.

The cleaning process included:

* Identifying phone numbers containing letters.
* Extracting numeric characters.
* Checking phone number lengths.
* Removing invalid 7-digit values.
* Converting empty values to missing values.
* Removing the international `00` prefix where applicable.
* Checking for suspicious repeated-digit values.

Phone numbers were kept as **strings**, not integers, because phone numbers are identifiers rather than quantities and may contain leading zeros or international prefixes.

Duplicate phone numbers were inspected but not automatically removed because multiple customers may legitimately share a phone number.

---

### 7. City Standardization

City names contained spelling mistakes, inconsistent capitalization, and alternative representations.

The cleaning process included:

* Removing unnecessary whitespace.
* Standardizing capitalization.
* Mapping known spelling variations to consistent city names.

Examples included:

* `algeirs`, `algies`, `alger` → `Algiers`
* `berlinn` → `Berlin`
* `cairoo`, `kairo` → `Cairo`
* `chigaco` → `Chicago`
* `duabi` → `Dubai`
* `huston` → `Houston`
* `londonn`, `londres` → `London`
* `los angelas`, `la` → `Los Angeles`
* `madird` → `Madrid`
* `maimi` → `Miami`
* `newyork`, `ney york` → `New York`
* `pariss` → `Paris`
* `seatle` → `Seattle`
* `torronto` → `Toronto`

---

### 8. Gender Standardization

The `gender` column contained multiple representations.

The following mappings were applied:

* `m`, `male` → `male`
* `f`, `female` → `female`
* `o`, `x` → `other`

The resulting categories were standardized into:

* `male`
* `female`
* `other`
* `unknown` where applicable

---

### 9. Active Status Standardization

The `is_active` column contained different representations of customer account status.

The following values were standardized:

**Active:**

* `yes`
* `y`
* `true`
* `1`

→ `active`

**Inactive:**

* `no`
* `n`
* `false`
* `0`

→ `inactive`

This created consistent categories for future analysis.

---

### 10. Notes Cleaning

The `notes` column contained many missing, empty, and placeholder values.

The cleaning process included:

* Removing leading and trailing whitespace.
* Converting text to lowercase.
* Converting empty strings to missing values.
* Converting placeholder values such as `-`, `unknown`, `n/a`, and `null` to missing values.
* Removing unnecessary special characters.

The notes were treated primarily as a data quality field because the available text was not suitable for meaningful sentiment analysis.

---

### 11. Birth Date Cleaning

The `birth_date` column contained multiple date formats and invalid values.

Examples of issues included:

* Different date formats.
* Dates written as text.
* Invalid calendar dates.
* Empty values.
* `Unknown`.
* `0000-00-00`.

The cleaning process used `dateutil.parser` to handle multiple date formats.

The following validation rules were applied:

* Missing values → `NaT`
* Known invalid values → `NaT`
* Invalid calendar dates → `NaT`
* Unrealistic birth years → `NaT`

Valid values were converted to Pandas datetime format.

---

### 12. Registration Date Cleaning

The `registration_date` column contained multiple date formats and invalid values.

The cleaning process included:

* Handling missing values.
* Removing known invalid placeholders.
* Parsing multiple date formats.
* Rejecting invalid calendar dates.
* Rejecting dates before the year 2000.
* Rejecting future registration dates.
* Converting valid values to Pandas datetime format.

---

### 13. Address Cleaning

The `address` column was cleaned by:

* Removing leading and trailing whitespace.
* Converting empty values to missing values.
* Collapsing multiple spaces.
* Standardizing whitespace.

Repeated addresses were not automatically treated as duplicate customers because multiple customers may legitimately share an address.

---

### 14. Final Data Quality Checks

After cleaning, the dataset was inspected again to verify the results.

The final validation included:

* Checking data types.
* Checking missing values.
* Checking duplicate customer IDs.
* Checking duplicate rows.
* Inspecting duplicate values.
* Reviewing unique categorical values.
* Reviewing random samples of the cleaned data.

The dataset was then exported as a cleaned CSV file.

---

## 🔍 Duplicate Analysis

A key part of the project was distinguishing between **duplicate values** and **duplicate customer records**.

Repeated values in columns such as:

* First names
* Last names
* Cities
* Countries
* Gender
* Birth dates
* Registration dates

are normal and do not necessarily indicate duplicate customers.

The main fields requiring additional investigation were:

* Duplicate email addresses
* Duplicate phone numbers
* Duplicate addresses

These values were inspected but not automatically deleted because they may legitimately be shared by multiple customers.

The `customer_id` column was checked separately as the main customer identifier.

---

## 🔄 Data Cleaning Workflow

```text
Raw Customer Dataset
        │
        ▼
Initial Data Inspection
        │
        ▼
Remove Empty Rows
        │
        ▼
Clean Customer IDs
        │
        ▼
Clean Names
        │
        ▼
Validate Emails
        │
        ▼
Clean Phone Numbers
        │
        ▼
Standardize Countries
        │
        ▼
Standardize Cities
        │
        ▼
Standardize Gender
        │
        ▼
Standardize Active Status
        │
        ▼
Clean Notes
        │
        ▼
Clean Birth Dates
        │
        ▼
Clean Registration Dates
        │
        ▼
Clean Addresses
        │
        ▼
Final Data Quality Checks
        │
        ▼
Export Cleaned Dataset
```

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Regular Expressions (Regex)**
* **python-dateutil**
* **Jupyter Notebook**
* **VS Code**
* **GitHub**

---

## 💡 Skills Demonstrated

This project demonstrates practical experience with:

* Data inspection
* Data cleaning
* Data validation
* Missing value handling
* Duplicate detection
* String manipulation
* Regular expressions
* Date parsing
* Data type conversion
* Categorical data standardization
* Data quality assessment
* Pandas DataFrames
* Python functions
* Data preparation workflows

---

## 📌 Key Learning Outcomes

This project taught me that professional data cleaning is not simply about deleting missing values or duplicates.

Data must be cleaned according to the **meaning and business context of each field**.

For example:

* Repeated names do not necessarily mean duplicate customers.
* Multiple customers may live in the same city.
* Multiple customers may share an address or phone number.
* Missing emails should not automatically lead to deleting customer records.
* Invalid dates should be handled according to defined validation rules.
* Phone numbers should be stored as strings rather than numerical values.
* Missing values should be treated according to the importance and meaning of each column.

The project also reinforced the importance of **validating data after each major transformation** instead of assuming that a cleaning operation worked correctly.

---

## 🚀 Future Improvements

The next stages of this project will include:

* Recreating the cleaning process using SQL.
* Comparing Python and SQL data cleaning approaches.
* Performing Exploratory Data Analysis (EDA).
* Creating visualizations using Python.
* Building a Power BI dashboard.
* Adding automated data quality tests.
* Storing the cleaned data in a relational SQL database.
* Developing a reusable data cleaning pipeline.

---

## 📂 Repository Structure

The current repository contains:

```text
customer-data-cleaning/
│
├── customers_dirty.csv
├── customers_clean.csv
├── customer_cleaning.ipynb
└── README.md
```

### File Descriptions

| File                      | Description                                                      |
| ------------------------- | ---------------------------------------------------------------- |
| `customers_dirty.csv`     | Original messy customer dataset before cleaning                  |
| `customers_clean.csv`     | Cleaned and standardized customer dataset                        |
| `customer_cleaning.ipynb` | Jupyter Notebook containing the complete Python cleaning process |
| `README.md`               | Project documentation                                            |

---

## ▶️ How to Run the Project

### Prerequisites

Install the required Python libraries:

```bash
pip install pandas numpy python-dateutil
```

### Steps

1. Clone or download this repository.
2. Open `customer_cleaning.ipynb` using Jupyter Notebook or VS Code.
3. Make sure `customers_dirty.csv` is available in the same project directory.
4. Run the notebook cells sequentially.
5. Review the cleaning and validation results.
6. Export the cleaned dataset.

---

## 📄 Project Status

**Status:** Completed — Initial Data Cleaning Project

This project represents my first portfolio project focused on practical data cleaning and data quality using Python and Pandas.

The next phase will recreate the cleaning process using **SQL**, followed by exploratory data analysis and visualization.

---

## 👩‍💻 Author

**Riche Lina**

Master's graduate in Statistics and Applied Economics, interested in **Data Analytics, Business Intelligence, Python, SQL, and Data-Driven Decision Making**.
