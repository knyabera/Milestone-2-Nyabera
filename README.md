# Drug-Associated Patient Falls Analysis

This project analyzes OpenFDA adverse event reports to identify drugs most frequently linked to patient falls. The analysis is implemented in `drug_associated_falls_analysis.ipynb`, which fetches fall-related reports from the OpenFDA Drug Adverse Event API and aggregates them by drug, sex, and other demographic factors.

## What it does
- Queries OpenFDA for adverse events tagged with fall-related MedDRA terms
- Ranks the top 25 drugs mentioned in fall reports
- Visualizes gender distribution and other demographics
- Provides summary charts and tables to support insights on fall risk

## Why it matters
Patient falls are a leading cause of injury, especially among older adults. This notebook helps surface medications that appear most often in fall-related adverse event reports, supporting exploratory analysis for clinicians, researchers, and patient safety teams.

## Requirements
Install the dependencies with:

```bash
pip install -r requirements.txt
```

## Run
Open and run `drug_associated_falls_analysis.ipynb` in Jupyter Notebook or JupyterLab. The notebook uses live queries to the OpenFDA API, so an internet connection is required.

## Notes
- The counts represent drug mentions within fall-tagged reports, not unique patients.
- The analysis is exploratory and depends on open adverse event reporting data.
- No API key is required for moderate query volumes, but one can be added if needed.
