# springer_capital_assessment

This repository contains the solution for the Springer Capital Data Engineering assessment. It includes data profiling, ETL pipeline, and business logic validation for referral processing.
springer_capital_assessment/
├─ notebooks/
│ ├─ data_profiling.py # Notebook for profiling tables
│ └─ your_script.py # Notebook version of ETL script
├─ output/
│ └─ Your_script.csv # Final referral report
├─ docs/
│ ├─ data_dictionary.xlsx # Data dictionary
|__ README.md # This file
├─ Dockerfile # Docker configuration to run the script


---

## Prerequisites

- Python 3.8+  
- Apache Spark 3.4+  
- PySpark library (`pip install pyspark`)  
- Docker (optional, for containerized execution)

---

## Running the ETL Script

### 1. Using PySpark directly:

```bash
cd notebooks
spark-submit your_script.py









1] Data Profiling
    Profiling script: notebooks/data_profiling.py
    Resulting report: output/Result of Data Profiling.docx

2] Data Processing and building final Output
    Business Logic Implemented
    Referral validation based on reward value, transaction status, and timing
    Source categorization (Online / Offline / Lead / Unknown)
    Local timezone adjustment for referral and transaction timestamps
    Business logic flags for valid/invalid referrals

3]Data Dictionary
    File: docs/data_dictionary.xlsx
    Contains table schemas, column descriptions, and example values.

4]Output
  Final report: output/Your_script.csv
  Contains calculated fields:
  referral_source_category,referral_at_local, transaction_at_local,is_business_logic_valid

5]Submission
All files have been pushed to this repository.
Repository includes:
 Python script (src/your_script.py)
 Dockerfile
 Notebooks
 Output CSV
 Data dictionary
 README.md
