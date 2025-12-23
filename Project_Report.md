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

### 🔍 National & State Overview
- Filter by **State**, **Year**, and **Fuel Category**
- Compare total generation vs installed capacity
- Identify top-performing states in clean vs fossil energy

<img width="1443" height="810" alt="Screenshot 2025-12-19 221753" src="https://github.com/user-attachments/assets/aa6240da-2bc7-498e-a00d-2363133ddfea" />

---

### ⚡ Clean vs Fossil Fuel Breakdown

#### 🔋 Clean Energy
- **Capacity:** 2.04M MW  
- **Generation:** 4.58M GWh  
- **Top State (Gen):** Karnataka  
- **Top State (Cap):** Tamil Nadu  
- **Fuel Share:** Hydro (38.56%), Solar (26.4%), Wind (20.5%), Nuclear (9.87%), Bioenergy (~4.67%)  
- **Efficiency (CF %):** Nuclear (75), Hydro (36), Wind (19), Solar (17), Bioenergy (16)

<img width="1442" height="812" alt="Screenshot 2025-12-19 221907" src="https://github.com/user-attachments/assets/6c5d445d-c220-4c99-89c8-63aecfe5ca79" />

---

#### 🔌 Fossil Energy
- **Capacity:** 2.84M MW  
- **Generation:** 14.01M GWh  
- **Top State (Gen):** Chhattisgarh  
- **Top State (Cap):** Maharashtra  
- **Fuel Share:** Coal (95.47%), Gas (4.48%), Other Fossil (~0.05%)  
- **Efficiency (CF %):** Coal (61), Gas (17), Other Fossil (4)

<img width="1445" height="815" alt="Screenshot 2025-12-19 221838" src="https://github.com/user-attachments/assets/3f5e3542-95f9-43d5-9eb8-23fcbf3ad297" />

---

#### 📈 Yearly Generation Trends

| Year | Clean Energy (GWh) | Fossil Energy (GWh) |
|------|---------------------|----------------------|
| 2020 | 685.59K             | 19.5K                |
| 2021 | 715.59K             | 22.7K                |
| 2022 | 809.52K             | 24.7K                |
| 2023 | 820.14K             | —                    |
| 2024 | 884.35K             | 25.9K                |

---

## 🛠️ Tools & Technologies
- **Power BI:** Interactive dashboard creation  
- **Excel:** Data cleaning and feature engineering  
- **Python (Pandas):** Validation and preprocessing

---

## 🔄 Conclusion
This dashboard transforms raw energy data into actionable insights. By contrasting clean and fossil fuel performance, it offers a clear lens into India's energy evolution and supports data-driven decision-making.
