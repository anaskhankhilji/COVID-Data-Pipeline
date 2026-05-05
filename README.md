# COVID-Data-Pipeline
End-to-end data engineering project processing COVID-19 data from S3. Data is cleaned, transformed, and modeled using a star schema for efficient analytics. Final dataset is loaded into Redshift, enabling fast SQL queries, reporting, and insights generation.
# Project Architecture
<img width="815" height="500" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/289d9775-a2f8-4ec5-b8be-cc24610738f1" />


## Data Architecture Workflow

### 1️⃣ Data Extraction

* 10 raw datasets are stored in **Amazon S3 (Data Lake)**.
* **AWS Glue Crawlers** automatically scan the data.
* Crawlers extract metadata and create structured tables in the Glue Data Catalog.

---

### 2️⃣ Data Transformation

* Data is queried using **Amazon Athena**.
* Transformation logic is applied to build analytical models:

  * 3 Dimension Tables
  * 1 Fact Table
* Further processing is done using **Python (Pandas DataFrames)** for cleaning and structuring data.

---

### 3️⃣ Data Loading

* Transformed datasets are stored back into **Amazon S3**.
* Data is then loaded into **Amazon Redshift** using the **COPY command** for high-performance analytics.

---

### 4️⃣ Data Analysis

* **Amazon Redshift Query Editor** is used for analysis.
* Insights are generated from structured datasets to support decision-making.

---

##  Tech Stack

* **AWS Glue** → Data extraction & transformation
* **Amazon S3** → Data lake storage
* **Amazon Athena** → SQL-based querying
* **Amazon Redshift** → Data warehouse & analytics
* **Python (Pandas)** → Data processing
* **VS Code** → Development environment

---

📊 Data Model

Fact Table: `factCovid`

| Column         | Type   | Description       |
| -------------- | ------ | ----------------- |
| fips           | bigint | FIPS code         |
| province_state | string | State or province |
| country_region | string | Country           |
| confirmed      | bigint | Confirmed cases   |
| deaths         | bigint | Deaths            |
| recovered      | bigint | Recovered cases   |

---

### Dimension Table: `dimRegion`

| Column         | Type   | Description       |
| -------------- | ------ | ----------------- |
| fips           | bigint | FIPS code         |
| province_state | string | State or province |
| country_region | string | Country           |

---

### Dimension Table: `dimHospital`

| Column        | Type   | Description   |
| ------------- | ------ | ------------- |
| fips          | bigint | FIPS code     |
| hospital_name | string | Hospital name |

---

### Dimension Table: `dimDate`

| Column | Type   | Description    |
| ------ | ------ | -------------- |
| date   | string | Date of record |

---

