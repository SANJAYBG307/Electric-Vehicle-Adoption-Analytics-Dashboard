# 📊 Electric Vehicle Adoption Analytics Dashboard

## 🚀 Project Overview
This project analyzes EV adoption using real-world population data and converts raw records into analysis-ready outputs for business decision-making.

It combines:
- Python-based cleaning and exploratory analysis
- Jupyter notebooks for stepwise analytics
- Power BI for dashboard storytelling
- Structured written findings for stakeholder communication

## 🎯 Business Questions
- How fast is EV adoption growing?
- Is demand shifting toward BEVs over PHEVs?
- Which regions, manufacturers, and models dominate?
- What does CAFV eligibility reveal about incentive alignment and data quality?

## 📈 KPI Snapshot
- Total Vehicles: 150,440
- Average Electric Range: 67.86 miles
- Total BEV Vehicles: 116,767 (77.62%)
- Total PHEV Vehicles: 33,673 (22.38%)

## 🔍 Key Insights
- BEVs are the dominant vehicle type, confirming a structural shift to fully electric mobility.
- Adoption accelerated strongly after 2020, with peak volume in 2023.
- Adoption is geographically concentrated in Washington State.
- Tesla leads both manufacturer and model rankings by a large margin.
- CAFV eligibility has a large unknown segment, indicating data quality improvement potential.

Detailed findings are documented in [reports/insights/ev_market_findings.md](reports/insights/ev_market_findings.md).

## 🛠️ Tech Stack
- Language: Python
- Libraries: Pandas, NumPy, Matplotlib, Seaborn
- Notebook Environment: Jupyter
- Dashboard Tool: Power BI

## 🔄 Workflow
1. Ingest raw EV data from CSV.
2. Clean and standardize data for analysis.
3. Perform EDA and KPI analysis in notebooks.
4. Build an interactive Power BI dashboard.
5. Summarize findings in a business-ready report.

## 📂 Standard Project Structure
```text
Electric Vehicle Analysis/
├── data/
│   ├── raw/
│   │   └── electric_vehicle_population_raw.csv
│   └── processed/
│       └── electric_vehicle_population_cleaned.csv
├── notebooks/
│   ├── 01_data_cleaning_preparation.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   └── 03_kpi_trend_dashboard_analysis.ipynb
├── dashboards/
│   └── ev_adoption_dashboard.pbix
├── reports/
│   ├── figures/
│   └── insights/
│       └── ev_market_findings.md
├── docs/
│   └── notes/
│       └── 01_project_stage_notes.md
├── requirements.txt
└── README.md
```

## ▶️ How to Run
1. Create and activate a Python virtual environment.
2. Install dependencies with:

```bash
pip install -r requirements.txt
```

3. Run notebooks in sequence from the notebooks folder.
4. Open dashboards/ev_adoption_dashboard.pbix in Power BI Desktop.

## 💡 Key Learnings
- End-to-end EV analytics workflow design
- Practical data cleaning and EDA execution
- KPI storytelling for business audiences
- Recruiter-ready documentation and project packaging

## 🔮 Future Improvements
- Add automated data-quality checks before EDA.
- Add forecasting for region-level EV adoption.
- Integrate charging infrastructure and policy datasets.
- Publish dashboard insights to Power BI Service.
