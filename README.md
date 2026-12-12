# Nobel Prize Winners, 1901 to 2026

My DS 220 Project 2. I used pandas to analyze every Nobel Prize winner from 1901 to 2026.

- `index.html` — rendered tutorial (served by GitHub Pages)
- `nobel_analysis.ipynb` — the notebook
- `data/laureate.csv` — copy of http://api.nobelprize.org/v1/laureate.csv (downloaded December 2026)

## Run it

```bash
python3 -m venv .venv
.venv/bin/pip install pandas numpy matplotlib seaborn jupyter
.venv/bin/jupyter nbconvert --to notebook --execute --inplace nobel_analysis.ipynb
.venv/bin/jupyter nbconvert --to html nobel_analysis.ipynb --output index
```
