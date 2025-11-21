# 🌍 Climate Conversations EDA Project  
A complete end-to-end exploratory analysis of a climate-related conversation dataset.  
This project covers **data cleaning**, **EDA**, and **time-series visualizations** to understand engagement patterns, posting trends, and dataset structure.

## 🔧 1. Data Cleaning & Preprocessing  
**Notebook:** `01_data_ingest_clean.ipynb`  
*(Text sourced and expanded from your uploaded README draft)* :contentReference[oaicite:1]{index=1}

Steps performed:

- Standardized column names  
- Dropped columns with >80% missing  
- Removed duplicate rows  
- Parsed the `date` column and extracted `year`, `month`, and `week`  
- Converted numeric-like text values to proper numeric types  
- Handled missing values appropriately  
- Saved the processed file to:

```
data/processed/climate_cleaned.csv
```

---

## 📊 2. Exploratory Data Analysis  
**Notebook:** `02_exploratory_visuals.ipynb`

Includes:

- Numeric distribution plots  
- Outlier detection (boxplots)  
- Correlation heatmap  
- Categorical feature frequency analysis  
- Summary statistics and engagement patterns  

This helps understand data structure and identify trends or anomalies.

---

## ⏱️ 3. Time-Series Visualizations  
**Notebook:** `03_time_visuals.ipynb`

Insights extracted:

- Weekly posting activity  
- Monthly trends across different years  
- Time-based variations in likes and comments  

> ⚠ Geo visualization was intentionally removed because the dataset does **not** contain latitude/longitude columns.

---

## 📦 How to Run the Project

1. Install dependencies:

```
pip install -r requirements.txt
```

2. Open notebooks in order:

- `01_data_ingest_clean.ipynb`
- `02_exploratory_visuals.ipynb`
- `03_time_visuals.ipynb`

3. Ensure the raw dataset is placed inside:

```
data/raw/climate_nasa.csv
```

---

## 🎯 Summary

This project demonstrates a full EDA workflow including:

- Data cleaning pipeline  
- Feature engineering (from date/time)  
- Distribution and correlation insights  
- Time-series patterns for climate-related conversations  
- Engagement-based understanding (likes & comments)

It is suitable for showcasing **Python**, **Pandas**, **Seaborn**, **Matplotlib**, and **business/data analyst skills**.
