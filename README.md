# CTGAN Synthetic Data for DDoS (CICDDoS2019)

Generate **tabular synthetic network-flow data** with **CTGAN**, and evaluate how well it matches/helps the real data.

> Main notebook: [`notebooks/CTGAN.ipynb`](notebooks/CTGAN.ipynb)

## Quick start
```bash
python -m venv venv
source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook             # open notebooks/CTGAN.ipynb
```

- Put real CSVs under `data/` (ignored by git).
- Run **TSTR** (Train on Synthetic, Test on Real) and **augmentation** experiments; report ROC-AUC **and PR-AUC**.

## Minimal CTGAN
```python
from ctgan import CTGANSynthesizer
ctgan = CTGANSynthesizer(epochs=300)
ctgan.fit(real_df, categorical_columns)
synthetic = ctgan.sample(len(real_df))
```

## Repo
```
ctgan-synthetic-ddos/
├─ notebooks/CTGAN.ipynb
├─ docs/
├─ requirements.txt
├─ .gitignore
├─ LICENSE
└─ README.md
```
