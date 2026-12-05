GRAMEENPHONE ANALYSIS PROJECT

OVERVIEW
Analysis of Grameenphone (GP) search demand and its position against Banglalink,
daily data 6 September to 4 December 2026. The data is search interest (it has
the structure of Google Trends exports). It is NOT subscriber, revenue, market
share or network data.

FOLDER STRUCTURE
Grameenphone_Analysis/
  data/raw/         Original CSV files, unmodified
  data/processed/   Cleaned datasets (written by the notebook)
  notebooks/        Grameenphone_Data_Analysis.ipynb (main analysis)
  reports/          Grameenphone_Analysis_Report.txt (business report)
  outputs/charts/   PNG charts and one interactive HTML chart
  outputs/tables/   Summary tables (CSV); 00_key_metrics.csv has headline numbers
  requirements.txt
  README.txt

INSTALLATION (Python 3.10 or newer)
  1. Extract the ZIP and open a terminal in Grameenphone_Analysis/
  2. python -m venv .venv
  3. Activate it
       Windows:      .venv\Scripts\activate
       macOS/Linux:  source .venv/bin/activate
  4. pip install -r requirements.txt

RUNNING
  Interactive:   jupyter lab notebooks/Grameenphone_Data_Analysis.ipynb
                 then Run > Run All Cells
  Command line:  jupyter nbconvert --to notebook --execute --inplace
                 notebooks/Grameenphone_Data_Analysis.ipynb   (one line)

Run from inside the project; all paths are relative. Running the notebook
rewrites data/processed/ and outputs/.

NOTES
- The interactive chart loads the Plotly script from the internet.
- The report is written by hand from the notebook's results. If you replace the
  data, the notebook outputs update but the report and the explanatory Markdown
  text do not.
- CSV outputs containing Bengali use UTF-8 with BOM so Excel displays them.
