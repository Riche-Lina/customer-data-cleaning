# Customer Data Cleaning with Python & Pandas

## 📋 Project Overview

This project focuses on cleaning and validating a messy customer dataset using **Python and Pandas**.

The dataset contains common real-world data quality issues, including missing values, inconsistent formatting, invalid email addresses, inconsistent phone numbers, multiple date formats, spelling variations, and non-standardized categorical values.

The goal of this project is to transform the raw customer data into a cleaner, more consistent, and analysis-ready dataset while documenting the data cleaning and validation process.

This project is part of my **Data Analyst portfolio** and demonstrates my practical understanding of data preparation and data quality management.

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
* Perform a final data quality assessment.
* Export the cleaned dataset for future analysis.

---

## 📊 Dataset Description

The dataset contains customer records with the following attributes:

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

The dataset was first inspected to understand its structure and identify potential data quality issues.

The inspection included:

* Checking the number of rows and columns.
* Reviewing column data types.
* Checking missing values.
* Inspecting unique values.
* Reviewing value distributions.
* Checking for duplicate records.
* Identifying inconsistent formats.

Completely empty rows were removed before beginning the detailed cleaning process.

---

### 2. Customer ID Cleaning

The `customer_id` column was inspected and converted to an integer data type.

The dataset was also checked for duplicate customer IDs to ensure that the customer identifier remained unique.

Customer IDs were treated as the main identifier for customer records.

---

### 3. First and Last Name Cleaning

The `first_name` and `last_name` columns were standardized by:

* Removing leading and trailing whitespace.
* Collapsing multiple spaces.
* Applying title case for consistent capitalization.
* Inspecting values containing unusual characters.

Repeated first or last names were not considered duplicate customer records because different customers can naturally have the same name.

---

### 4. Email Address Cleaning and Validation

Email addresses were cleaned and validated using Python and regular expressions.

The cleaning process included:

* Removing leading and trailing whitespace.
* Converting email addresses to lowercase.
* Identifying empty values.
* Validating email structure using a regular expression.
* Replacing invalid email addresses with missing values.
* Rechecking the column after cleaning.

The project also includes an `email_valid` validation step to identify whether an email address matches the expected format.

Duplicate email addresses were inspected rather than automatically removed, as the same email address may potentially be shared by multiple customers.

---

### 5. Country Standardization

Country values contained inconsistent representations and spelling variations.

The cleaning process included:

* Removing unwanted special characters.
* Removing leading and trailing whitespace.
* Converting values to lowercase before standardization.
* Mapping inconsistent values to standardized country names.

Examples of standardized values included:

* `algeria`, `algerie`, `dz` → `Algeria`
* `egypt`, `egpyt` → `Egypt`
* `germany`, `germny`, `deutschland` → `Germany`
* `usa`, `us` → `United States`
* `uk`, `england`, `britain` → `United Kingdom`
* `uae`, `emirates` → `United Arab Emirates`

This process reduced inconsistencies and made country values more suitable for analysis.

---

### 6. Phone Number Cleaning

Phone numbers contained different formats, lengths, and some invalid text values.

The cleaning process included:

* Identifying phone numbers containing letters.
* Removing non-numeric characters.
* Checking phone number lengths.
* Removing phone numbers with a length of 7.
* Removing empty phone number values.
* Removing the international dialing prefix `00` when present.
* Checking for suspicious phone numbers consisting of repeated digits.

Phone numbers were not automatically formatted according to country because the dataset contains customers from multiple countries and the available data was not sufficient to reliably determine the correct local format for every record.

Duplicate phone numbers were inspected rather than automatically deleted because multiple customers may legitimately share a phone number.

---

### 7. City Standardization

City names contained spelling mistakes, inconsistent capitalization, and alternative representations.

The cleaning process included:

* Removing leading and trailing whitespace.
* Removing unwanted special characters.
* Standardizing capitalization.
* Mapping known spelling variations to consistent city names.

Examples included:

* `algeirs`, `algies`, `alger` → `Algiers`
* `berlinn` → `Berlin`
* `bosotn` → `Boston`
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

The standardized city values can now be used more reliably for grouping and analysis.

---

### 8. Gender Standardization

The `gender` column contained multiple representations.

The cleaning process included:

* Converting values to lowercase.
* Standardizing abbreviated values.

The following mappings were applied:

* `m` → `male`
* `f` → `female`
* `o` → `other`
* `x` → `other`

The resulting categories were standardized as:

* `male`
* `female`
* `other`
* `unknown` / missing values where applicable

Repeated gender values are expected and do not represent duplicate customer records.

---

### 9. Active Status Standardization

The `is_active` column contained several representations of active and inactive statuses.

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

This created consistent categories for customer account status.

---

### 10. Notes Cleaning

The `notes` column contained many missing, empty, and placeholder values.

The cleaning process included:

* Removing leading and trailing whitespace.
* Converting text to lowercase.
* Converting empty strings to missing values.
* Converting placeholder values such as `-`, `unknown`, `n/a`, and `null` to missing values.
* Removing unnecessary special characters.

The notes were not used for sentiment analysis because the text did not represent meaningful customer feedback or opinions. The content was primarily noisy or synthetic text, so it was treated as a data quality issue rather than a natural language analysis task.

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

The cleaning process used `dateutil.parser` to support multiple date formats.

The following validation rules were applied:

* Missing values → `NaT`
* Known invalid values → `NaT`
* Invalid calendar dates → `NaT`
* Birth years outside the defined acceptable range → `NaT`

The final values were converted to a proper Pandas datetime format.

---

### 12. Registration Date Cleaning

The `registration_date` column also contained multiple date formats and invalid values.

The cleaning process included:

* Handling missing values.
* Removing known invalid placeholders.
* Parsing multiple date formats using `dateutil.parser`.
* Rejecting invalid calendar dates.
* Rejecting registration dates before the year 2000.
* Rejecting registration dates later than the current date.
* Converting valid values to Pandas datetime format.

This ensures that registration dates are suitable for future time-based analysis.

---

### 13. Address Cleaning

The `address` column was cleaned by:

* Removing leading and trailing whitespace.
* Replacing empty strings with missing values.
* Collapsing multiple spaces.
* Standardizing whitespace across string columns.

Repeated addresses were not automatically treated as duplicate customers because multiple customers may legitimately share the same address.

---

### 14. Final Data Type Optimization

After cleaning, Pandas' `convert_dtypes()` method was used to convert columns to appropriate data types where possible.

Empty strings across the dataset were also replaced with missing values.

The final dataset was then inspected using:

* `info()`
* Missing value counts
* Duplicate row checks
* Duplicate value analysis
* Descriptive statistics
* Random samples

---

## 🔍 Duplicate Value Analysis

The project distinguishes between **duplicate values** and **duplicate customer records**.

Repeated values in columns such as:

* First names
* Last names
* Cities
* Countries
* Gender
* Birth dates
* Registration dates

are generally normal and do not necessarily indicate duplicate customers.

The main areas requiring further investigation are:

* Duplicate email addresses
* Duplicate phone numbers
* Duplicate addresses

These values were inspected but not automatically removed because they may legitimately be shared by multiple customers.

The `customer_id` column was checked separately as the primary customer identifier.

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
Clean First & Last Names
        │
        ▼
Validate Email Addresses
        │
        ▼
Standardize Phone Numbers
        │
        ▼
Standardize Country Names
        │
        ▼
Standardize City Names
        │
        ▼
Standardize Gender Values
        │
        ▼
Standardize Active Status
        │
        ▼
Clean Notes
        │
        ▼
Parse & Validate Birth Dates
        │
        ▼
Parse & Validate Registration Dates
        │
        ▼
Clean Addresses
        │
        ▼
Optimize Data Types
        │
        ▼
Final Data Quality Check
        │
        ▼
Cleaned Dataset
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

## 💡 Key Skills Demonstrated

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
* Basic data preparation workflows

---

## 📌 Key Learning Outcomes

This project helped me understand that data cleaning is not simply about deleting missing values or duplicates.

A professional data cleaning process requires understanding the context and meaning of each column.

For example:

* Repeated names do not necessarily mean duplicate customers.
* Multiple customers may share the same city.
* Multiple customers may share an address or phone number.
* Missing emails should not automatically lead to deleting customer records.
* Invalid dates should be identified and handled according to business rules.
* Missing values should be treated based on the meaning and importance of each field.

The project also demonstrated the importance of **validating data after cleaning rather than assuming that a transformation was successful**.

---

## 🚀 Future Improvements

Future versions of this project could include:

* Recreating the cleaning process using SQL.
* Performing exploratory data analysis (EDA).
* Building visualizations using Python.
* Creating a Power BI dashboard.
* Adding automated data quality tests.
* Building a reusable data cleaning pipeline.
* Storing the cleaned data in a relational SQL database.
* Comparing the Python and SQL cleaning approaches.

---

## 📂 Project Structure

```text
customer-data-cleaning/
│
├── data/
│   ├── customers_dirty.csv
│   └── customers_clean.csv
│
├── notebooks/
│   └── customer_cleaning.ipynb
│
└── README.md
```

---

## ▶️ How to Run

### Prerequisites

Install the required Python libraries:

```bash
pip install pandas numpy python-dateutil
```

### Steps

1. Clone or download the repository.
2. Open `customer_cleaning.ipynb` in Jupyter Notebook or VS Code.
3. Make sure the raw dataset is available in the expected `data/` directory.
4. Run the notebook cells sequentially.
5. Review the data quality checks and cleaning results.
6. Export the cleaned dataset for further analysis.

---

## 📄 Project Status

**Status:** Completed — Initial Data Cleaning Project

This project represents my first portfolio project focused on practical data cleaning and data quality using Python and Pandas.

Future improvements will expand the project into SQL-based data cleaning, exploratory data analysis, visualization, and business intelligence.

---

## 👩‍💻 Author

**Riche Lina**

Aspiring Data Analyst with a background in Statistics and Applied Economics, interested in data analytics, business intelligence, Python, SQL, and data-driven decision making.
