# ETL Pipeline – Multi-Format Data Processing

This project implements a simple **ETL (Extract, Transform, Load) pipeline** built with Python as part of the IBM Data Engineering Professional Certificate.

The pipeline extracts data from multiple file formats, transforms and standardizes the data, and loads the cleaned dataset into a single CSV file ready to be inserted into a database.

---

## Project Overview

Many real-world data systems receive information from different sources and formats.  
This project demonstrates how to build a basic ETL workflow that consolidates structured data from multiple file types into a unified dataset.

Source formats processed in this pipeline:

- CSV
- JSON
- XML

The output is a **clean and structured CSV dataset** ready for database ingestion.

---

## ETL Workflow

The pipeline follows the standard ETL architecture:

CSV + JSON + XML
↓
Extract
↓
Transform
↓
Load
↓
Final Clean CSV


### 1. Extract
Data is read from multiple file formats:
- CSV files
- JSON files
- XML files

### 2. Transform
The transformation process includes:
- Standardizing column names
- Combining datasets
- Cleaning and formatting values

### 3. Load
The processed data is exported as a **clean CSV file**, ready to be loaded into a relational database.

---

## Technologies Used

- Python
- Pandas
- CSV / JSON / XML processing
- ETL concepts

---

## Project Structure
```
├── CARS_IBM_ETL/
|
| | ├── log_file.txt
| | ├── transformed_data.csv
│ | ├── etl.py 
│ │ ├── used_car_prices1.csv
│ │ ├── used_car_prices1.json
│ │ ├── used_car_prices1.xml
│ | ├── used_car_prices2.csv
│ | ├── used_car_prices2.json
│ | ├── used_car_prices2.xml
│ | ├── used_car_prices3.csv
│ | ├── used_car_prices3.json
│ | ├── used_car_prices3.xml
│
└── README.md
```
---

## How to Run the Project

1. Clone the repository
  git clone https://github.com/alejandrogch7/used_cars_ETL

2. Navigate to the project folder
  cd used_cars_ETL

4. Run the ETL script
  python etl.py

The final processed dataset will be generated in the `transformed_data.csv` file.

---

## Learning Goals

This project helped reinforce the following Data Engineering concepts:

- ETL pipeline structure
- Data extraction from multiple formats
- Data transformation and standardization
- Preparing datasets for database ingestion

---

## Future Improvements

Possible improvements for this project include:

- Loading the data directly into a database (PostgreSQL or MySQL)
- Automating the pipeline with Airflow
- Adding logging and error handling
- Containerizing the pipeline with Docker

---

## Author

Alejandro Gonzalez Chaparro

Economist | Data Engineer | Data Analyst

GitHub: https://github.com/alejandrogch7  
LinkedIn: https://www.linkedin.com/in/alejandrogc-data/
















