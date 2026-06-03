# 🌍 V-Dem Democracy Dashboard
### EDA Course Project — Exploratory Data Analysis

---

## 📌 Project Overview

An interactive data visualization dashboard built on the **Varieties of Democracy (V-Dem) v16** dataset.  
The dashboard explores 202 countries from **1789 to 2025** across 400+ democracy indicators using  
Python, Pandas, Matplotlib, Seaborn, and Streamlit.

---

## 📁 Folder Structure

```
dashboard_project/
├── data/
│   └── V-Dem-CY-Full_Others-v16.csv   ← Original dataset (do NOT rename)
├── notebooks/
│   └── analysis.ipynb                 ← EDA notebook
├── app.py                             ← Main Streamlit dashboard
├── charts.py                          ← All chart/visualisation functions
├── filters.py                         ← All filter/data processing functions
├── requirements.txt                   ← Python dependencies
└── README.md                          ← This file
```

---

## ⚙️ How to Install & Run

### Step 1 — Install dependencies
```bash
pip install -r requirements.txt
```

### Step 2 — Run the dashboard
```bash
streamlit run app.py
```

The dashboard will open automatically in your browser at `http://localhost:8501`

---

## 📊 Charts Included (All 10 Required + 2 Bonus)

| # | Chart Type | What It Shows |
|---|-----------|---------------|
| 1 | **Pie Chart** | Share of countries by world region |
| 2 | **Histogram** | Frequency distribution of any democracy index |
| 3 | **Line Chart** | Global democracy index trends over time |
| 4 | **Bar Chart** | Average democracy score by world region |
| 5 | **Scatter Plot** | Relationship between any two indicators |
| 6 | **Box Plot** | Score spread and outliers by region |
| 7 | **Heatmap** | Correlation matrix of all V-Dem indicators |
| 8 | **Area Chart** | Share of democracies over time (filled) |
| 9 | **Count Plot** | Observation count by world region |
| 10 | **Violin Plot** | Score distribution and density by region |
| ⭐ | **Radar Chart** *(Bonus)* | Five democracy dimensions by region |
| ⭐ | **Bubble Chart** *(Bonus)* | GDP vs democracy, sized by population |

---

## 🔧 Dashboard Filters

| Filter | Type | Description |
|--------|------|-------------|
| Year Range | Slider | Filter data between any two years |
| World Region | Multi-select | Filter by one or more world regions |
| Democracy Score | Range Slider | Filter by Electoral Democracy score (0–1) |
| Countries | Multi-select | Select specific countries |
| Country Search | Text Input | Search countries by keyword |
| Reset Filters | Button | Resets all filters to default |

> All charts update **simultaneously and dynamically** when any filter changes.

---

## 💡 Key Insights

- **Third Wave of Democracy** (post-1974): the share of electoral democracies rose from ~30% to ~55%.
- **Western Europe & North America** consistently score highest on all democracy dimensions.
- **MENA** (Middle East & North Africa) scores lowest on electoral democracy and women's empowerment.
- **Strong positive correlation** between Rule of Law and Liberal Democracy (r ≈ 0.97).
- **Corruption** has declined globally since ~1990, but remains high in Sub-Saharan Africa and MENA.
- **Women's political empowerment** has improved in all regions since 1990, but gaps remain large.
- **Democratic backsliding** since 2010 is visible in countries like Hungary, Turkey, and Venezuela.

---

## 🛠️ Technical Stack

| Tool | Role |
|------|------|
| Python 3.x | Core language |
| Pandas | Data loading, cleaning, filtering |
| NumPy | Numerical operations |
| Matplotlib | Core chart creation |
| Seaborn | Statistical visualizations |
| Streamlit | Interactive dashboard framework |

---

## 📂 Dataset

- **Name:** V-Dem-CY-Full_Others-v16.csv
- **Source:** V-Dem Institute (Varieties of Democracy), Version 16
- **Coverage:** 202 countries, 1789–2025, 4600+ columns
- **License:** CC BY 4.0

---

*Instructor: Ali Hassan Sherazi | Course: Exploratory Data Analysis | Submission: 05-June-2026*
