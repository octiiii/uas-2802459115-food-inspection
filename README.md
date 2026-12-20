# Prioritising Food Safety Inspections with Predictive Analytics — City of Chicago

**UAS Take-Home Project · Enterprise Analytics (ISYS6933003)**

| | |
|---|---|
| **Name** | Octiara Adrienne Putry Leong |
| **NIM** | 2802459115 |
| **Class** | LA18 |
| **Lecturer** | Richard Wiputra |

## Case summary

The Chicago Department of Public Health (CDPH) inspects thousands of food establishments with a limited number of inspectors, and about one in four routine (canvass) inspections ends in failure. Routine inspections are not ordered by risk, so an establishment with serious food safety problems may wait weeks before it is visited. Acting as a business analyst for the CDPH inspection planning manager, I cleaned 318,460 inspection records, analysed 122,035 inspections from July 2018 to November 2026, trained a model that predicts whether an establishment will fail its next routine inspection, and simulated how risk-based ordering would change the results. With the same inspection capacity, ordering inspections by predicted risk finds **62% more failures** (497 vs 307 at 10% capacity) and finds failing establishments **2.8 days earlier** on average. The recommendation is to schedule routine inspections each month from a model-based priority list.

## Dataset

| | |
|---|---|
| **Name** | Food Inspections (ID 4ijn-s7e5), City of Chicago / CDPH |
| **Source URL** | https://data.cityofchicago.org/d/4ijn-s7e5 |
| **License** | Published for free public use under the City of Chicago Data Portal Terms of Use |
| **Downloaded** | 17 November 2026 |
| **Size** | 318,460 records × 17 columns (January 2010 – 13 November 2026) |

The raw export is stored compressed as `data/raw/food_inspections_20261117.csv.xz` because the uncompressed file is larger than GitHub's 100 MB limit. The full and most recent dataset can be downloaded from the source URL above.

## Key questions

| Analytics type | Key question |
|---|---|
| **Descriptive** — what happened? | Which facility types, inspection types and areas fail most often, and what are the most common violations? |
| **Predictive** — what will happen? | Can we predict whether an establishment will fail its next routine (canvass) inspection? |
| **Prescriptive** — what should we do? | If inspectors can only visit a limited number of establishments, which should they visit first, and how many more failures would that find? |

## Dashboard

**Tableau Public:** https://public.tableau.com/views/DashboardEnterpriseAnalytics/WhatHappened

The dashboard opens without a login and has two pages:

- **What Happened** — KPI cards, fail rate by year, map by zip code, fail rate by facility group and inspection type, the ten most common violations, and filters for year, facility group and inspection group.
- **What To Do Next** — KPI cards, the Top 10 establishments to inspect first (prediction view), failures found by inspection capacity, and the model's feature importance.

Screenshots are in `dashboard/screenshots/`.

## Repository structure

```
├── README.md
├── report/                 Final report (DOCX and PDF)
├── notebook/               2802459115_analysis.ipynb
├── dashboard/screenshots/  Dashboard screenshots
├── data/
│   ├── raw/                Original export (compressed CSV)
│   └── processed/          Clean data and results used by the dashboard
├── pipeline/               data_pipeline.png
└── requirements.txt        Library versions
```

## How to run the notebook

The notebook is saved with all outputs, so every table and chart can be read directly on GitHub without running it. It was developed and run in **Google Colab**. It uses relative paths (`../data/raw`, `../data/processed`, `../pipeline`), so it must be run from inside the `notebook/` folder of this repository.

**Option 1 — Google Colab (recommended, the way it was built)**

1. Download this repository: **Code → Download ZIP**, then unzip it.
2. Upload the unzipped folder to **your own** Google Drive and name it `Final Project Enterprise Analytics`, so the notebook is at `MyDrive/Final Project Enterprise Analytics/notebook/2802459115_analysis.ipynb`.
3. Open that notebook in Colab (right-click → **Open with → Google Colaboratory**).
4. Choose **Runtime → Run all**. When asked, allow Colab to access **your** Google Drive; the first cell mounts it and moves into the `notebook/` folder. If you saved the folder under a different name, change the path in the first cell.

Colab already has all the required libraries, so nothing needs to be installed.

**Option 2 — on your own computer (Jupyter or VS Code)**

1. Download or clone this repository.
2. Install the libraries listed in `requirements.txt`: `pip install -r requirements.txt`.
3. Open `notebook/2802459115_analysis.ipynb` from inside the `notebook/` folder and run all cells. The Google Drive step in the first cell is skipped automatically outside Colab.

The random seed is fixed (`RANDOM_STATE = 42`), so the results are reproducible. The notebook saves its outputs to `data/processed/`, which are the data sources of the Tableau dashboard.

## Use of AI tools

I used **Claude (Anthropic)** as allowed by the UAS guide. I used it to discuss ideas and methods, explain and draft Python code, debug errors in Google Colab and Tableau, get guidance on Tableau and GitHub, draft and tidy the structure and language of the report, and draft the pipeline diagram, which I edited and finalised in Canva myself. I typed and ran the notebook myself, checked every number in the report against my own notebook output, and chose the case, the charts and the dashboard design myself. The full disclosure, with example prompts and what I changed, is in Appendix A of the report.
