# data_analytics_task1Apex
 Read the dataset , Identify issues (missing values, duplicates, wrong formats)  , Clean the dataset  ,Create 1–2 new useful columns , Export the cleaned dataset
# Data Immersion & Wrangling Project

## Project Overview

This project focuses on data cleaning, transformation, and preparation using Python and Pandas. The objective is to convert raw project management data into a clean and analysis-ready dataset by identifying data quality issues, handling inconsistencies, and creating useful derived features.

## Dataset Description

The dataset contains project management information including:

* Project Name
* Task Name
* Assigned To
* Start Date
* Days Required
* End Date
* Progress

The data represents tasks assigned to employees across different projects and tracks their progress and completion timelines.

## Tools Used

* Python
* Pandas
* NumPy
* Google Colab
* GitHub

## Data Quality Assessment

The following checks were performed:

### Missing Values

* Identified missing values using Pandas.
* Applied appropriate handling techniques where required.

### Duplicate Records

* Checked for duplicate rows.
* Removed duplicate records to maintain data integrity.

### Data Type Validation

* Verified column data types.
* Converted date columns into proper datetime format.

## Data Cleaning Steps

1. Loaded the Excel dataset.
2. Inspected dataset structure and column names.
3. Removed duplicate records.
4. Handled missing values.
5. Standardized column names.
6. Converted date fields to datetime format.
7. Validated data consistency.

## Feature Engineering

The following new columns were created:

### Duration_Days

Calculated the number of days between Start Date and End Date.

### Task_Status

Derived task status based on progress values:

* Completed
* In Progress
* Not Started

### Start_Month

Extracted month names from task start dates.

### Progress_Percentage

Converted progress values into percentage format.

## Results

The cleaned dataset is:

* Free from duplicate records.
* Properly formatted for analysis.
* Enhanced with additional business insights.

## Output Files

* Raw Dataset (.xlsx)
* Cleaned Dataset (.csv)
* Google Colab Notebook (.ipynb)
* README.md

## Skills Demonstrated

* Data Wrangling
* Data Cleaning
* Data Transformation
* Feature Engineering
* Exploratory Data Analysis
* Python Programming
* Pandas Library

## Conclusion

This project demonstrates the complete data preparation workflow required before performing analytics or machine learning. The final dataset is structured, consistent, and ready for further business analysis and visualization.
