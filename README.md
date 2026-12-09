# NHS England A&E Performance Dashboard, 2025-26

Module 2691 Data Visualisation: code submission for "Data-Driven Visual Storytelling".

Data: NHS England, Monthly A&E Attendances and Emergency Admissions, April 2025 to March 2026 (provider level, aggregate, no patient-identifiable data).

## Contents

| Path | What it is |
|---|---|
| `NHS_AE_Dashboard.ipynb` | Main notebook: download, cleaning, exploration, figures, Power BI exports, tests, Dash app |
| `NHS_AE_Dashboard_executed.ipynb` | Same notebook with all outputs (run on the real data) |
| `app.py`, `requirements.txt`, `Procfile` | Plotly Dash web app and deployment files (Render / any Gunicorn host) |
| `data/raw/` | 12 monthly CSV files as downloaded from NHS England |
| `data/ae_2025_26_clean.csv` | Cleaned dataset (2,377 rows, 204 organisations, 121 Type 1 trusts) |
| `data/ae_2025_26_official_totals.csv` | NHS England national totals used for reconciliation |
| `figures/` | Exploratory figures and the infographic (PNG and PDF) |
| `outputs/test_results.csv` | 14 automated tests (all PASS) |
| `outputs/sus_responses.csv` | SUS template: replace the example row with real participants |
| `outputs/dashboard_static.html` | Static HTML snapshot of the dashboard |
| `powerbi/` | Star-schema tables (CSV and `NHS_AE_PowerBI.xlsx`), `measures.dax`, `nhs_ae_theme.json`, `powerbi_expected_values.csv` |
| `powerbi/pbip/` | Power BI Project (PBIP) version of the model and report, which opens in Power BI Desktop (Windows) |
| `powerbi_scripts/` | Power Query (M) queries and the TMDL script used to build the published report |
| `screenshots/` | Dash app and Power BI report screenshots used in the report |

## Run the notebook and the Dash app

```bash
pip install -r requirements.txt
jupyter notebook NHS_AE_Dashboard.ipynb    # Run All: downloads data if data/raw is missing
python app.py                              # then open http://127.0.0.1:8050
```

To deploy, push this folder to a Git repository and create a Render "Web Service". The start command is `gunicorn app:server`, which is already in the `Procfile`.

## Power BI report

The live report is **NHS AE Performance Dashboard 2025-26**, stored in *My workspace* in the Power BI service. Its semantic model is **NHS AE Performance 2025-26**.

- **Page 1, Overview:** KPI card, region slicer, 4-hour trend, DTA waits, regional bars, regional scorecard.
- **Page 2, Trust ranking:** all 121 Type 1 trusts, listed worst-first.

To get a `.pbix` copy, open the report in the Power BI service and choose **File → Download this file**.

To rebuild the model from scratch:

1. Open Power BI and choose **Get data → Blank query**.
2. Paste each `powerbi_scripts/*.pq` query, using the file name as the query name, in this order: `ae_staging`, then `fact_ae_monthly`, `dim_org`, `dim_date`.
3. Disable load on `ae_staging`.
4. Open TMDL view and run `measures_and_relationships.tmdl`.

Alternatively, import the CSV or XLSX files in `powerbi/` and paste the measures from `measures.dax`.

Check the results against `powerbi/powerbi_expected_values.csv`. Expected values include 27,976,025 attendances, 74.9% (all types) and 60.9% (Type 1).
