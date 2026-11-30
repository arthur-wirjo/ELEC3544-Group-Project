# ELEC3544 Group 23: Predicting HKU CC Course Performance Metrics

Arthur Wirjolukito, Daren Choi. Report commit: `a1b2c3d` (tag v1.0-report).

## Structure
- `extract/`: scrapers (sis, cc-site, enrol-stat, richku). SIS and richku need credentials.
- `main_dataset/`: cached JSONs, `main_dataset_construction.ipynb`, final CSVs
- `models/`: `pred-effective.ipynb` (5×5 CV, Figures 1–3, Table 1)
- `analysis/`: EDA notebooks
- `recommendation_engine/`: `recommendation_and_evaluation.ipynb` (Tables 2–4, Figure 4)

## Reproduce (no credentials needed)
1. `pip install -r requirements.txt`
2. Run `main_dataset/main_dataset_construction.ipynb`. It uses the cached `ric_llm_scores.json`. Set `RUN_LLM=False` to skip API calls (if your notebook has this switch).
3. Run `models/pred-effective.ipynb`.
4. Run `recommendation_engine/recommendation_and_evaluation.ipynb`.

Seeds: `random_state=42` throughout. Environment: Python 3.10.12, Google Colab.

## Data notes
SIS and richku data are scraped from login-protected sites for coursework only. [Add anonymisation and permission note.] No credentials are committed.

## AI tools
See report, "AI Tool Use" section.
