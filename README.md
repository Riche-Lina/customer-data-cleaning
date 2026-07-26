# Customer Data Cleaning with Python & Pandas

## Project Overview

This project focuses on cleaning and validating a messy customer dataset using **Python and Pandas**.

The original dataset contains real-world data quality issues commonly found in business databases, including missing values, inconsistent formatting, invalid dates, inconsistent categorical values, invalid email addresses, inconsistent phone number formats, spelling variations, and noisy text.

The goal of this project was to transform the raw dataset into a cleaner, more consistent, and analysis-ready dataset while documenting the data quality issues and the decisions made during the cleaning process.

---

## Objectives

The main objectives of this project were to:

* Inspect the structure and quality of the raw dataset.
* Identify missing values and inconsistent data.
* Remove completely empty rows.
* Validate and clean customer IDs.
* Clean and validate email addresses.
* Standardize phone numbers.
* Standardize country names.
* Standardize city names.
* Standardize gender values.
* Parse and validate birth dates.
* Parse registration dates.
* Clean address values.
* Clean and standardize notes.
* Handle missing values appropriately.
* Check for duplicate values and potential duplicate records.
* Perform a final data quality assessment.
* Export the cleaned dataset for future analysis.

---

## Dataset

The dataset represents customer information and contains the following fields:

| Column              | Description                                 |
| ------------------- | ------------------------------------------- |
| `customer_id`       | Unique identifier assigned to each customer |
| `first_name`        | Customer's first name                       |
| `last_name`         | Customer's last name                        |
| `email`             | Customer's email address                    |
| `phone`             | Customer's phone number                     |
| `gender`            | Customer's gender                           |
| `birth_date`        | Customer's date of birth                    |
| `registration_date` | Date the customer registered                |
| `country`           | Customer's country                          |
| `city`              | Customer's city                             |
| `address`           | Customer's address                          |
| `is_active`         | Customer's active status                    |
| `notes`             | Additional customer notes                   |

---

## Data Quality Issues Identified

The initial dataset contained several data quality problems.

### Missing Values

Missing values were identified across several columns, including:

* Email
* Phone
* Gender
* Birth date
* Registration date
* Address
* Notes
* Active status

Missing values were handled according to the context of each column rather than automatically removing all incomplete records.

---

### Customer ID

Customer IDs were inspected and converted to an integer data type.

The dataset was also checked for duplicate customer IDs.

**Result:** Customer IDs were unique in the cleaned dataset.

```python
customers["customer_id"] = customers["customer_id"].astype(int)
```

---

### First and Last Names

Names were cleaned and standardized to improve consistency.

Repeated first and last names were not automatically treated as duplicate customers because different customers can naturally have the same name.

---

### Email Addresses

Email addresses were inspected and validated.

The cleaning process included:

* Standardizing email formatting.
* Identifying invalid email formats.
* Marking invalid email addresses as missing values.
* Creating a validation check to distinguish valid and invalid emails.

Duplicate email addresses were identified for further investigation rather than automatically deleting records.

---

### Phone Numbers

Phone numbers contained different formats and lengths.

The cleaning process included:

* Removing unnecessary formatting characters.
* Keeping numeric characters.
* Standardizing international prefixes.
* Removing the `00` international dialing prefix where appropriate.
* Identifying unusually short phone numbers.
* Treating invalid or unusable phone numbers as missing values.

Phone numbers were also checked for duplicate values.

Duplicate phone numbers were not automatically removed because the same phone number may legitimately be shared by multiple customers.

---

### Country Names

Country values were inconsistent in the original dataset.

Examples of inconsistencies included:

* Different capitalization.
* Abbreviations.
* Alternative country names.
* Different representations of the same country.

Country names were standardized into consistent categories.

The final dataset contained **9 standardized country categories**.

---

### City Names

City values were also standardized.

The cleaning process addressed:

* Inconsistent capitalization.
* Spelling variations.
* Common misspellings.

The final dataset contained **15 standardized city categories**.

Repeated cities were considered normal because many customers can live in the same city.

---

### Gender

Gender values originally appeared in multiple formats, including:

* `M`
* `m`
* `Male`
* `male`
* `MALE`
* `F`
* `f`
* `Female`
* `female`
* `FEMALE`
* `O`
* `X`
* `Other`
* `Unknown`

The values were standardized into consistent categories:

* `male`
* `female`
* `other`
* `unknown`

This reduced inconsistent representations of the same category.

---

### Birth Dates

Birth dates were stored using many different formats, including:

* `YYYY-MM-DD`
* `DD-MM-YYYY`
* `DD/MM/YYYY`
* `YYYYMMDD`
* Dates written in words
* Invalid calendar dates
* Empty values
* `Unknown`
* `0000-00-00`

The `dateutil` parser was used to handle multiple date formats.

Invalid or impossible dates were converted to missing values.

The cleaned column was converted to a proper datetime data type.

Example:

```python
from dateutil.parser import parse
```

A validation column was also used during the cleaning process to identify successfully parsed dates.

---

### Registration Dates

Registration dates also appeared in multiple formats.

The dates were parsed and converted into a consistent datetime format to make them suitable for future analysis.

---

### Address

Addresses were inspected for missing values and repeated values.

Repeated addresses were not automatically considered duplicate customers because multiple customers may legitimately share an address.

---

### Active Status

The `is_active` column contained multiple representations of the same concepts, including:

* `yes`
* `y`
* `true`
* `1`
* `active`
* `no`
* `n`
* `false`
* `0`
* `inactive`

These values were standardized into two consistent categories:

* `active`
* `inactive`

---

### Notes

The `notes` column contained a large number of missing values and some noisy text.

The cleaning process included:

* Converting empty values to missing values.
* Standardizing text formatting.
* Removing unnecessary special characters and emojis where appropriate.
* Preserving meaningful text.

The notes were not analyzed using sentiment analysis because the text did not contain meaningful customer feedback or opinions. The content was mostly random or synthetic text and therefore was treated as noisy data rather than sentiment data.

---

## Duplicate Value Review

Duplicate values were investigated across the dataset.

It is important to distinguish between **duplicate values** and **duplicate records**.

Repeated values in the following columns are generally expected:

* First names
* Last names
* Cities
* Countries
* Gender
* Birth dates
* Registration dates

For example, two different customers can have the same first name or live in the same city.

The main areas requiring further investigation were:

* Duplicate email addresses
* Duplicate phone numbers
* Duplicate addresses

These values were not automatically deleted because they may legitimately be shared by multiple customers.

Customer IDs were checked as the primary identifier, and no duplicate customer IDs were found.

---

## Data Cleaning Workflow

The overall workflow was:

```text
Raw Customer Dataset
        │
        ▼
Initial Data Inspection
        │
        ▼
Remove Completely Empty Rows
        │
        ▼
Clean Customer IDs
        │
        ▼
Clean Names
        │
        ▼
Validate Email Addresses
        │
        ▼
Standardize Phone Numbers
        │
        ▼
Standardize Countries
        │
        ▼
Standardize Cities
        │
        ▼
Standardize Gender Values
        │
        ▼
Parse Birth Dates
        │
        ▼
Parse Registration Dates
        │
        ▼
Clean Addresses
        │
        ▼
Clean Notes
        │
        ▼
Handle Missing Values
        │
        ▼
Check Duplicates
        │
        ▼
Final Data Quality Check
        │
        ▼
Cleaned Dataset
```

---

## Technologies Used

* **Python**
* **Pandas**
* **Regular Expressions (Regex)**
* **python-dateutil**
* **Jupyter Notebook**
* **VS Code**
* **GitHub**

---

## Key Skills Demonstrated

This project demonstrates practical skills in:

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
* Basic data engineering concepts

---

## Project Structure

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

## Before and After

### Before Cleaning

The original dataset contained:

* Inconsistent capitalization.
* Multiple representations of the same categories.
* Invalid email addresses.
* Inconsistent phone number formats.
* Multiple date formats.
* Invalid dates.
* Missing values.
* Spelling variations in city names.
* Country name inconsistencies.
* Noisy text in the notes column.

### After Cleaning

The cleaned dataset provides:

* Consistent categorical values.
* Standardized country and city names.
* Validated email addresses.
* Standardized phone numbers.
* Proper datetime columns.
* Standardized gender categories.
* Cleaned text fields.
* Clearly identified missing values.
* Verified unique customer IDs.
* Improved overall data consistency.

---

## Key Learning Outcomes

Through this project, I learned that data cleaning is not simply about deleting missing values or duplicates.

A professional data cleaning process requires understanding the meaning of each column and making decisions based on the context of the data.

For example:

* A repeated name does not necessarily mean a duplicate customer.
* A repeated phone number may be shared by family members.
* A missing email should not automatically result in deleting the customer.
* An invalid date should be investigated and handled carefully.
* Missing values should be treated differently depending on the business context.

This project helped me develop a better understanding of **data quality, data validation, and the importance of documenting cleaning decisions**.

---

## Future Improvements

Future versions of this project could include:

* Repeating the cleaning process using SQL.
* Performing exploratory data analysis (EDA).
* Creating visualizations using Python.
* Building a Power BI dashboard.
* Adding automated data quality checks.
* Creating a reusable data cleaning pipeline.
* Connecting the cleaned dataset to a relational SQL database.

---

## Author

**Rich Lina**

Aspiring Data Analyst with a background in Statistics and Applied Economics, interested in data analytics, business intelligence, Python, SQL, and data-driven decision making.
