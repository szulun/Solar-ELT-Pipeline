# Solar-ELT-Pipeline
End-to-end ELT pipeline on solar power data — Pandas, SQLite, SQL CTEs, Matplotlib, Airflow



# ☀️ Solar Power Generation — End-to-End ELT Pipeline

A production-grade ELT pipeline built on real solar power generation data, simulating the day-to-day work of a Data Engineer.

---

## 📌 Project Overview

**Scenario:** The Asset Management team needs a reliable, automated pipeline that consolidates raw inverter and weather sensor data into a structured SQLite database for analyst consumption.

**Core Question:** Which solar inverters are underperforming and need maintenance?

---

## 🗂️ Dataset

Download from Kaggle: [Solar Power Generation Data](https://www.kaggle.com/datasets/anikannal/solar-power-generation-data)

Place the following files in the project root directory:
```
Plant_1_Generation_Data.csv
Plant_2_Generation_Data.csv
Plant_1_Weather_Sensor_Data.csv
Plant_2_Weather_Sensor_Data.csv
```

| Dataset | Rows | Cols | Description |
|---------|------|------|-------------|
| Gen Plant 1 | 68,778 | 7 | Inverter-level generation data |
| Gen Plant 2 | 67,698 | 7 | Inverter-level generation data |
| Weather Plant 1 | 3,182 | 6 | Ambient & module temperature, irradiation |
| Weather Plant 2 | 3,259 | 6 | Ambient & module temperature, irradiation |

---

## 🏗️ Pipeline Architecture

```
Extract → EDA → Transform → Load → Analyze → Visualize → Schedule
Kaggle    Look   Clean/Merge  SQLite  SQL CTEs   Charts      Airflow DAG
```

### Step 1 — Extract
- Load 4 raw CSV files from Kaggle using Pandas

### Step 2 — EDA (Exploratory Data Analysis)
- Inspect schema, data types, null values, duplicates
- **Key finding:** Plant 1 uses `dd-mm-yyyy` date format while Plant 2 uses ISO 8601 (`yyyy-mm-dd`) — must be handled explicitly in Transform

### Step 3 — Transform
- **3a:** Parse dates, normalise column names to lowercase, add `plant` identifier
- **3b:** Combine both plants (`pd.concat`), merge generation + weather data (`pd.merge`) on `date_time` and `plant`
- **3c:** Forward-fill sensor dropout gaps, engineer new features (`efficiency`, `hour`, `date`)

### Step 4 — Load
- Write final merged DataFrame (136,476 rows × 14 columns) to SQLite
- In production: targets BigQuery / Snowflake / Redshift

### Step 5 — Analyze (SQL + CTEs)
| Query | Business Question |
|-------|-------------------|
| 5a Daily yield | How much power did each plant generate per day? |
| 5b Inverter ranking | Which inverters are consistently top / bottom performers? |
| 5c Anomaly detection | Which inverters are underperforming vs plant average? (maintenance alert) |

### Step 6 — Visualize
| Chart | Description |
|-------|-------------|
| 6a Bar chart | Inverter average DC power by plant |
| 6b Scatter plot | Irradiation vs DC power (physical validation) |
| 6c Line chart | 34-day daily AC yield trend — Plant 1 vs Plant 2 |
| 6d Heatmap | Avg DC power by hour × date (peak generation windows) |

### Step 7 — Schedule (Airflow DAG)
- DAG topology: `start → extract → validate_raw → transform → load → quality_checks → end`
- Scheduled daily at **06:00 UTC**
- `catchup=False` to prevent backfilling on first deploy
- `retries=2` for transient network errors
- `email_on_failure` for on-call ops team awareness

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python / Pandas | Data manipulation |
| NumPy | Feature engineering |
| SQLite / SQLAlchemy | Relational data store |
| SQL CTEs | Business analysis queries |
| Matplotlib / Seaborn | Visualisation |
| Apache Airflow | Pipeline orchestration |

---

## 📊 Key Findings

- Inverters flagged for maintenance are identified when DC power is **>10% below plant average**
- Peak generation window: approximately **10:00–14:00** local time
- Irradiation shows strong positive correlation with DC power output — confirming data integrity

---

## 🚀 How to Run

1. Clone this repo
2. Download the dataset from Kaggle and place CSVs in the project root
3. Open `solar_pipeline.ipynb` in Google Colab or Jupyter
4. Run all cells top to bottom

---

## 📁 Project Structure

```
├── solar_pipeline.ipynb       # Main notebook
├── README.md                  # This file
├── .gitignore                 # Excludes .db, kaggle.json, CSVs
├── chart_inverter_performance.png
├── chart_irradiation_vs_power.png
├── chart_daily_yield.png
└── chart_hourly_heatmap.png
```

---

## .gitignore

```
*.db
*.sqlite
*.csv
kaggle.json
__pycache__/
.ipynb_checkpoints/
```
