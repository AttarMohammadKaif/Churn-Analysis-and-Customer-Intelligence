# Churn Analysis & Customer Intelligence

An end-to-end data analysis project identifying key drivers of customer attrition and segmenting customer behavior to support data-driven retention strategies.

---

## Project Overview
Customer churn directly impacts recurring revenue and long-term growth. This project extracts raw customer records from a relational SQLite database, performs data cleaning, feature engineering, and exploratory data analysis (EDA) in Python, and exports a clean, analytics-ready dataset for reporting.

## Tech Stack & Tools
* **Programming & Analysis:** Python, Pandas, NumPy
* **Database:** SQLite (`customer_churn.db`)
* **Visualization & Environment:** Jupyter Notebook, Matplotlib / Seaborn
* **Data Export:** CSV (`exported_churn_data.csv`)

## Repository Structure
```text
├── chrun_analysis.ipynb       # Data extraction, cleaning, EDA, and churn analysis notebook
├── customer_churn.db          # Source SQLite relational database
├── exported_churn_data.csv    # Processed and cleaned dataset ready for BI/reporting
├── .gitignore                 # Excludes local virtual environment (.venv)
└── README.md                  # Project documentation
