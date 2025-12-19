# ⚡ India's Electricity Generation Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

## 👤 Author Details
* **Name:** Aryan Sunil Bendre
* **Course:** S.Y. B.Sc. Data Science
* **College:** B.K. Birla College, Kalyan

---

## 📝 Executive Summary
**Objective:** To develop an interactive Power BI dashboard that visualizes India's electricity generation mix and capacity additions over time. This project aims to facilitate data-driven policy recommendations for energy analysts and stakeholders interested in India's clean energy transition.

## 📂 Data Overview
* **Data Provider:** Ember Energy (Publicly available dataset).
* **Dataset Name:** India Electricity Data (Monthly and Yearly National/State Level Data).
* **Source Link:** [Ember Energy Data](https://ember-energy.org/data/india-electricity-data/).
* **Dimensions:** 4,189 Rows × 9 Columns.
* **Key Metrics:**
    * **Generation (GWh):** Electricity generation by source (Coal, Gas, Hydro, Solar, Wind, etc.).
    * **Capacity (MW):** Power generation capacity installed for various sources.

---

## ⚙️ Technical Methodology (ETL Process)
The project followed a rigorous ETL (Extract, Transform, Load) workflow using **Excel** and **Python (Google Colab)**.

### Phase 1: Data Ingestion & Validation (Python)
The raw CSV files were ingested into Google Colab for automated validation.
* **Duplicate Check:** A check for full duplicate rows was performed. No duplicate rows were found, confirming unique observations.
* **Null Value Handling:**
    * **Issue:** Null values were detected in the core metric column, `Value` (111 count).
    * **Resolution:** These were imputed with `0` to ensure missing data periods were treated as zero generation/capacity rather than errors.

### Phase 2: Structural Pruning (Excel)
Post-validation, the dataset was streamlined in Excel to focus on relevant metrics.
* **Column Removal:** Redundant columns including `Country`, `Country code`, `State code`, `State code type`, and `Subcategory` were dropped.
* **Scope Filtering:** The analysis was strictly limited to absolute **Generation (GWh)** and **Capacity (MW)**. Rows related to emissions and percentage values (%) were removed.

### Phase 3: Feature Engineering
To enable high-level dashboard filtering, a new categorical column titled **`Fuel Type`** was created.
* **Clean Fuel:** Aggregation of non-fossil sources (Hydro, Solar, Wind, Bioenergy, Nuclear).
* **Fossil Fuel:** Aggregation of carbon-emitting sources (Coal, Gas, Other Fossil).
* **Final Validation:** Data types were confirmed to ensure the `Value` column was treated numerically and date fields were recognized correctly.

---

## 📊 Dashboard Visualizations
The final Power BI dashboard allows users to filter by **State**, **Year**, and **Fuel Category**.

<img width="1443" height="810" alt="Screenshot 2025-12-19 221753" src="https://github.com/user-attachments/assets/b5f4ce5c-bbb4-4160-8dfb-314c130c9dce" />



### 1. National Overview
**Insights:** Trends in total electricity generation vs. installed capacity across India.

### 2. State-wise Analysis
**Insights:** A geographical breakdown identifying which states are leading in "Clean Fuel" adoption versus those reliant on "Fossil Fuel".

---

## 🛠️ Tools & Technologies
* **Microsoft Power BI:** For data visualization and interactive reporting.
* **Microsoft Excel:** For structural pruning, feature engineering, and initial inspection.
* **Python (Pandas/Colab):** For statistical validation and null value imputation.

---

## 🔄 Conclusion
This project successfully transforms raw energy data into actionable insights. By categorizing fuel sources into **Clean** vs. **Fossil**, the dashboard provides a clear picture of India's progress toward sustainable energy goals.
