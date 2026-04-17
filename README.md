# 📊 Electric Vehicle Adoption Analytics Dashboard

## 🚀 Project Overview

This project analyzes electric vehicle (EV) adoption trends using real-world population data and transforms raw records into analysis-ready outputs for business storytelling.

The workflow combines:
- **Data cleaning and exploratory analysis in Jupyter notebooks**
- **Visual analytics in Power BI**
- **Insight communication through a structured findings report**

The objective is to help stakeholders understand market growth, technology mix (BEV vs PHEV), geographic concentration, and manufacturer/model performance.

---

## 🎯 Business Goal

Build an end-to-end analytics project that answers:
- How fast is EV adoption growing?
- Is the market shifting toward BEVs or PHEVs?
- Which regions, manufacturers, and models dominate?
- What does CAFV eligibility indicate about policy alignment and data quality?

---

## 📈 KPI Snapshot

- 🚗 **Total Vehicles:** 150,440
- 🔋 **Average Electric Range:** 67.86 miles
- ⚡ **Total BEV Vehicles:** 116,767 (**77.62%**)
- 🔌 **Total PHEV Vehicles:** 33,673 (**22.38%**)

---

## 🔍 Key Insights

- **BEV dominance:** BEVs hold over 77% share, confirming a strong shift toward fully electric mobility.
- **Rapid growth phase:** Adoption accelerated sharply after 2020, with the highest volume observed in 2023.
- **Geographic concentration:** EV adoption is heavily concentrated in Washington State, with Seattle-area hubs leading.
- **Manufacturer concentration:** Tesla leads by a wide margin, indicating strong brand concentration in the market.
- **Model preference:** Tesla Model Y and Model 3 are the most popular models; demand is skewed toward high-performance BEVs.
- **CAFV data gap:** A large portion of records is marked as unknown CAFV eligibility, highlighting data-quality opportunity.

Detailed narrative is available in [findings.md](findings.md).

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook
- **Dashboarding:** Power BI (.pbix)

---

## 🔄 Project Workflow

1. **Data Ingestion**
   - Load raw EV population data from CSV.
2. **Data Cleaning & Preparation**
   - Handle missing values, standardize fields, and prepare analysis-ready datasets.
3. **Exploratory Data Analysis (EDA)**
   - Analyze adoption trends, EV type distribution, geography, and market leaders.
4. **Dashboard Development**
   - Build an interactive Power BI dashboard for KPI monitoring and storytelling.
5. **Insight Documentation**
   - Summarize business findings in a recruiter-friendly report.

---

## 📂 Project Structure

```text
Electric Vehicle Analysis/
├── data/
│   ├── raw/
│   │   └── Electric_Vehicle_Population_Data.csv
│   └── processed/
│       └── Electric_Vehicle_Population_Data_Cleaned.csv
├── notebooks/
│   ├── stage1.md
│   ├── stage2.ipynb
│   ├── stage3.ipynb
│   └── stage4.ipynb
├── figures/
├── electric_vehicle_dashboard.pbix
├── findings.md
├── requirements.txt
└── README.md
```

---

## ▶️ How to Run

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open notebooks from the `notebooks/` folder in Jupyter.
4. Open `electric_vehicle_dashboard.pbix` in Power BI Desktop to explore the dashboard.

---

## 💡 Key Learnings

- Built practical experience in EV domain analysis and KPI storytelling.
- Strengthened skills in Python-based data cleaning and exploratory analytics.
- Improved ability to convert analysis into decision-ready business insights.
- Practiced presenting technical outputs in recruiter-friendly documentation.

---

## 🔮 Future Improvements

- Add automated data validation checks before analysis.
- Add trend forecasting for EV adoption by year and region.
- Include charging-infrastructure data for deeper geographic context.
- Publish a lightweight web version of dashboard insights.

---

## 📬 Contact

If you found this project useful or would like to collaborate, feel free to connect.
