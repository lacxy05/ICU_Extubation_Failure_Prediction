# Data-Driven Prediction of Extubation Failure in the ICU: A Retrospective Analysis of the MIMIC-III Database

## Project Overview

This project develops a Machine Learning pipeline to predict
**extubation failure within 48 hours** in Intensive Care Unit (ICU)
patients using Electronic Health Record (EHR) data extracted from the
**MIMIC-III database**.

The analysis integrates SQL-based data extraction with Python-based
preprocessing, feature engineering, and model training to identify
patients at risk of respiratory failure after mechanical ventilation
withdrawal.

------------------------------------------------------------------------

## Report

The full project methodology, experimental design, and clinical
interpretation are detailed in:

📄 `Report_ICU_Extubation_Failure_Prediction.pdf`

------------------------------------------------------------------------

## Repository Structure

```
├── Report_ICU_Extubation_Failure_Prediction.pdf
├── main_analysis/ 
│ └── extubation_failure_prediction.ipynb 
├── sql_queries/
│ ├── S1_cohort.txt 
│ ├── S2_labs_cohort_60.txt 
│ ├── S2_labs_pct_0.txt 
│ ├── S3_vitals_cohort_60.txt 
│ └── S3_vitals_pct_0.txt
```
------------------------------------------------------------------------

## Folder Description

### 📁 main_analysis

Contains the primary analysis workflow.

#### extubation_failure_prediction.ipynb

This notebook includes:

-   Data loading and preprocessing
-   Feature transformation and cleaning
-   Missing data imputation
-   Dataset preparation
-   Machine Learning model training
-   Model evaluation and visualization

------------------------------------------------------------------------

### 📁 sql_queries

This folder contains all SQL scripts required to:

-   Define the patient cohort
-   Extract laboratory variables
-   Extract vital signs
-   Perform completeness filtering
-   Generate intermediate datasets used by the Python pipeline

------------------------------------------------------------------------

## ⚠️ IMPORTANT --- Database Requirement

All SQL queries **must be executed using the MariaDB implementation of
the MIMIC-III database**.

### Required Workflow

1.  Install and configure the MIMIC-III database in MariaDB.
2.  Execute the SQL scripts located in `sql_queries/`.
3.  Export or store the query outputs.
4.  Place the generated datasets inside `main_analysis/`.

The Python notebook depends on these generated datasets.\
If the SQL queries are not executed beforehand, the analysis pipeline
will not run correctly.

------------------------------------------------------------------------

## Data Source

This project uses:

**MIMIC-III v1.4 Database**\
(Medical Information Mart for Intensive Care)

Access requires credentialed approval via PhysioNet.

------------------------------------------------------------------------

## Technologies Used

-   Python
-   Jupyter Notebook
-   Pandas
-   Scikit-learn
-   SQL
-   MariaDB
-   MIMIC-III Clinical Database

------------------------------------------------------------------------

## Reproducibility

To reproduce the results:

1.  Obtain MIMIC-III database access.
2.  Load the database into MariaDB.
3.  Run SQL scripts in `sql_queries`.
4.  Move extracted datasets into `main_analysis`.
5.  Execute `extubation_failure_prediction.ipynb`.

------------------------------------------------------------------------

## Contributors

This project was developed collaboratively by Laia Colomé Xicoy, Rajae El Gaouzi and Joana Ros Alonso.

------------------------------------------------------------------------

## Contact

If you have any questions or feedback regarding this project, please feel free to reach out:


* **Laia Colomé Xicoy**
  * Email: [lcolxic@gmail.com](mailto:lcolxic@gmail.com)
  * LinkedIn: [Profile](https://www.linkedin.com/in/laia-colom%C3%A9-xicoy-983788243/)
  * GitHub: [github.com/lacxy05](https://github.com/lacxy05)

* **Joana Ros Alonso**
  * Email: [joana.ros.alonso@gmail.com](mailto:joana.ros.alonso@gmail.com)
  * LinkedIn: [Profile](https://www.linkedin.com/in/joana-ros-alonso-414a5629b/)
  * GitHub: [github.com/traspami](https://github.com/traspami)


## Disclaimer

This project is intended for research and educational purposes only and
does not provide clinical decision support.

------------------------------------------------------------------------

## References

See the full reference list in `Report_ICU_Extubation_Failure_Prediction.pdf`.
