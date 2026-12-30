# UK Crime Data Engineering and Analysis Pipeline

## Project Overview

This project demonstrates an end-to-end data engineering pipeline using Python to process, transform and integrate UK police crime data, population estimates and socioeconomic deprivation indicators.

The project covers January 2024 to December 2025 and focuses on four police forces in England.

The objective is to transform fragmented raw datasets into a structured, validated and analysis-ready reporting dataset suitable for business intelligence, crime analysis and dashboard development.

## Project Scope

The analysis covers:

- Metropolitan Police Service
- West Midlands Police
- West Yorkshire Police
- Merseyside Police

## Project Results

| Metric | Result |
|---|---:|
| Monthly crime source files | 96 |
| Total crime records represented | 3,858,081 |
| Police forces | 4 |
| Reporting period | 24 months |
| Crime categories | 14 |
| Final reporting rows | 1,344 |
| Final dataset columns | 10 |
| Missing values in final dataset | 0 |
| Duplicate reporting records | 0 |

## Tools and Technologies

- Python
- Pandas
- Jupyter Notebook
- Pathlib
- Microsoft Excel
- CSV
- ETL (Extract, Transform, Load)

## Data Sources

The project integrates three main datasets:

### Police Crime Data

Monthly street-level crime records containing police force information, crime categories and reporting dates.

### Population Data

Office for National Statistics (ONS) mid-year population estimates for 2024 and 2025, used to calculate population-adjusted crime rates.

### Deprivation Data

English Indices of Deprivation 2025, used to calculate population-weighted income and employment deprivation rates.

A geographical lookup dataset was also used to associate local authority districts with police force areas.

## Data Engineering Pipeline

### 1. Data Ingestion

- Identified crime CSV files across multiple directories.
- Checked monthly file availability.
- Inspected raw data structures.
- Processed individual files before combining aggregated results.

### 2. Data Cleaning and Transformation

- Investigated missing values and potential duplicate records.
- Standardised police force names.
- Extracted reporting years and months.
- Prepared population estimates.
- Standardised geographical identifiers.
- Formatted reporting columns.

### 3. Data Aggregation

Aggregated crime records by police force, year, month and crime category using Pandas groupby operations.

### 4. Data Integration

Combined crime, population and deprivation datasets using validated many-to-one joins.

Performed checks to ensure that joins did not introduce additional records or change total crime counts.

### 5. Feature Engineering

Created analytical fields including:

- Crime rate per 1,000 residents
- Month number for chronological reporting
- Population-weighted income deprivation rate
- Working-age population-weighted employment deprivation rate

The monthly crime rate was calculated using:

Crime Rate = (Crime Count / Population) × 1,000

### 6. Data Validation

Performed validation checks for:

- Missing values
- Duplicate reporting records
- Invalid crime counts
- Invalid population values
- Missing population and deprivation information
- Record count consistency
- Crime count consistency before and after joins

### 7. Data Export

Exported the final reporting dataset to CSV format for further analysis and business intelligence reporting.

## Pipeline Architecture

Raw Crime Data + Population Data + Deprivation Data

↓

Data Ingestion and Inspection

↓

Data Cleaning and Transformation

↓

Data Aggregation

↓

Data Integration and Feature Engineering

↓

Data Validation

↓

Final Reporting Dataset

## Crime Records by Police Force

| Police Force | Crime Records |
|---|---:|
| Metropolitan Police Service | 2,279,745 |
| West Midlands Police | 664,403 |
| West Yorkshire Police | 609,992 |
| Merseyside Police | 303,941 |
| **Total** | **3,858,081** |

## Data Dictionary

| Column | Description |
|---|---|
| Police_Force | Reporting police force |
| Year | Reporting year |
| Month | Reporting month |
| Crime_Type | Crime category |
| Crime_Count | Aggregated number of crime records |
| Population | Mid-year population estimate |
| Crime_Rate_per_1000 | Monthly category-specific crime rate per 1,000 residents |
| Month_Number | Numerical month for chronological sorting |
| Income_Deprivation_Rate | Population-weighted income deprivation rate |
| Employment_Deprivation_Rate | Working-age population-weighted employment deprivation rate |

## Skills Demonstrated

- Python programming
- Data engineering
- ETL pipeline development
- Multi-file data ingestion
- Data cleaning and preprocessing
- Data aggregation
- Data integration
- Feature engineering
- Data quality assurance
- Geographical data mapping
- Population-weighted calculations
- Socioeconomic data analysis
- Technical documentation

## Repository Contents

- `crime_pipeline.ipynb` – Jupyter Notebook containing the complete data processing workflow.
- `crime_reporting.csv` – Final processed reporting dataset.
- `README.md` – Project documentation.

## How to Use

Download the final CSV file to explore the processed dataset using Python, Excel, Tableau or Power BI.

The Jupyter Notebook provides the documented data engineering workflow. Reproducing the complete pipeline requires the original crime, population, deprivation and geographical lookup datasets, organised according to the notebook's directory structure.

## Potential Applications

- Regional crime trend analysis
- Population-adjusted crime comparisons
- Socioeconomic and crime analysis
- Public sector reporting
- Business intelligence dashboards
- Resource planning and decision support

## Limitations

- The project covers four selected police forces rather than the entire United Kingdom.
- Recorded crime does not necessarily represent all crime occurring within an area.
- Population estimates are annual, while crime records are aggregated monthly.
- Deprivation indicators are aggregated at police force level.
- Relationships between deprivation and crime should not be interpreted as evidence of causation.

## Future Improvements

- Develop an interactive Power BI or Tableau dashboard.
- Automate monthly crime data ingestion.
- Extend the pipeline to additional police forces.
- Implement automated data quality tests.
- Integrate the reporting dataset into a SQL database.

## Conclusion

This project demonstrates my ability to process large volumes of raw data, integrate multiple datasets and develop a structured data engineering pipeline using Python.

The final reporting dataset provides a foundation for crime analysis, socioeconomic research and interactive business intelligence reporting.

## Author

**Mina Bahia**

GitHub: [MinaBahia](https://github.com/MinaBahia)
