# 🌞 Solar Plant Data Analysis Project

## 📊 Dataset Overview

This project uses two primary datasets:  
- **Solar generation data**  
- **Localised weather sensor data**  

Both datasets span **15/05/2020 to 17/06/2020**, with measurements recorded every **15 minutes**.  
Data was downloaded on **11/09/2025**.

---

## 🔆 Solar Generation Dataset

**Shape:** 67,698 rows × 7 columns

**Columns:**
- **Datetime** – Time interval for each record *(object)*  
- **Plant ID** – Unique solar plant identifier *(int64)*  
- **Source Key** – Inverter identifier *(object)*  
- **DC Power** – Solar panel generation *(float64)*  
- **AC Power** – Inverter generation *(float64)*  
- **Daily Yield** – Energy generated during the day *(float64)*  
- **Total Yield** – Cumulative generation *(float64)*  

---

## 🌦 Weather Dataset

**Shape:** 3,259 rows × 6 columns

**Columns:**
- **Datetime** – Time interval for each record *(object)*  
- **Plant ID** – Solar plant identifier *(int64)*  
- **Source Key** – Weather sensor identifier *(object)*  
- **Ambient Temperature** – Temperature at the sensor *(float64)*  
- **Module Temperature** – Temperature of the PV module *(float64)*  
- **Irradiation** – Sun hours (irradiance reading) *(float64)*  

📚 **Dataset Source:**  
*Kaggle – Solar Power Data*  
https://www.kaggle.com/datasets/pythonafroz/solar-power

---

## 🎯 Business Objectives

The primary objective is to analyse photovoltaic generation and weather conditions to:

- Identify correlations between production and environmental variables  
- Detect potential system faults or underperformance  
- Investigate when and where faults occurred  
- Propose remediation strategies for issues identified  

---

## 🧾 Conclusions

The analysis revealed the following:

- **Production drops occurred during specific morning and midday intervals.**
- These events were **site-wide**, indicating potential large-scale faults.
- **Certain inverters consistently underperformed** compared to the site average.
- **Suspected cause of the site-wide faults:** grid connection issues or grid export constraints.
- The **dates, times, and inverter IDs** associated with these issues are summarised in the project presentation.

**Recommendation:**  
Carry out further inverter-level analysis using additional operational and electrical data to confirm the root causes and assess long-term performance trends.


---

## 🗂 Project Plan

1. Extract the datasets from Kaggle and load them into the analysis environment  
2. Perform data cleaning and preprocessing  
3. Conduct **Exploratory Data Analysis (EDA)** to understand relationships  
4. Investigate specific intervals of underperformance to pinpoint system faults  

---

## 🛠 Analysis Techniques

All work was performed in **Python 3.14.0** using **Jupyter Notebooks**.

### Data Cleaning
- Compared dataset row counts and identified a large discrepancy  
- Checked for null values and duplicate rows (none found)  
- Determined discrepancy caused by repeated time intervals for multiple inverters  
- Confirmed datetime alignment between datasets  

### EDA & Feature Engineering
- Converted `Datetime` columns to `datetime64[ns]`  
- Merged solar and weather datasets after:  
  - Dropping `Plant ID` and renaming `Source Key` → `Inverter Key` (solar)  
  - Dropping `Plant ID` and `Source Key` (weather)  
- Verified complete correspondence between solar and weather readings  
- Added date-based columns to support time-based analysis  
- Created new dataframes for:  
  - Site-average AC/DC generation vs irradiance  
  - Total inverter generation  
  - Pivoted inverter performance tables  

### Visualisation & Analysis
- Used pair plots, scatter plots, line graphs, and bar charts for correlations  
- Investigated unexpected low-generation periods  
- Ruled out module temperature and system design issues  
- Visualised daily production with hourly AC/DC power and irradiation  
- Analysed inverter performance using sunburst charts and bar plots  

---

## 🚧 Development Roadmap & Main Challenges

- Initial analysis used **Solar Plant 1**, but this dataset was corrupt:  
  - Inverter performance was off by a factor of 10 (9.7% instead of ~97%)  
- Switched to **Solar Plant 2**, which provided accurate performance levels  
- To accurately measure inverter-level performance, future datasets should include:  
  - Inverter string capacities  
  - Installed peak AC/DC capacities  

**Recommendation:**  
Collect inverter capacity data before performing future analyses.

---

## 📦 Data Analysis Libraries

| Library        | Version |
|----------------|---------|
| pandas         | 2.3.3   |
| numpy          | 2.3.4   |
| matplotlib     | 3.10.7  |
| seaborn        | 0.13.2  |
| scipy          | 1.16.3  |
| sklearn        | 1.7.2   |
| plotly         | 6.4.0   |
| statsmodels    | 0.14.5  |

---

## 🙏 Credits

This project uses teaching materials from the **Code Institute – Data Analytics with AI Bootcamp**, which supported:

- Data cleaning  
- Feature engineering  
- Exploratory analysis  
- Visualisation  

Additional adapted code:

- Daily generation & feature engineering:  
  https://www.kaggle.com/code/pythonafroz/solar-power-generation-forecast  

- Pair plots & correlation visuals:  
  https://github.com/KMarsh-code/Healthcare-Insurance-Analysis
