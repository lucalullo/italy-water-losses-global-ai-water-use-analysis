# Italy Water Losses & Global AI Water Use

**An exploratory analysis of Italian drinking water distribution losses in 2022 and estimated global AI operational water consumption in 2025 - examining regional differences, national losses, and direct and indirect water consumption.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) [![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/lucalullo/italy-water-losses-global-ai-water-use)

[Kaggle dataset](https://www.kaggle.com/datasets/lucalullo/italy-water-losses-global-ai-water-use)

## At a glance

| | |
|---|---|
| **Period** | 2022 (Italy), 2025 (global AI estimates) |
| **Geographic scope** | Italy, national and regional levels; global AI |
| **Focus** | Drinking water distribution losses; direct and indirect AI operational water consumption |
| **Sources** | ISTAT (2024), Alex de Vries-Gao, *Patterns* (2026), as described in the notebook |
| **Data** | One CSV file with 24 observations and 14 columns |
| **Methods** | Exploratory data analysis, regional comparisons, visualization of estimate ranges |
| **Stack** | Python, pandas, Matplotlib, Jupyter |

## Key findings

The original notebook highlights four findings:

1. **National water losses:** Italy recorded 3,388.2 billion liters of drinking water distribution losses in 2022, equivalent to 42.4% of water entering the networks.
2. **Regional differences:** Basilicata recorded the highest loss rate (65.5%), while Emilia-Romagna recorded the lowest (29.7%).
3. **Global AI water consumption:** estimated operational water consumption in 2025 ranged from 312.5 to 764.6 billion liters.
4. **AI water consumption components:** indirect electricity-related consumption (280.3-685.7 billion liters) exceeds direct cooling consumption (32.2-78.9 billion liters) at both estimate endpoints.

These are descriptive findings from the notebook. The indicators represent distinct processes and should not be used to determine which activity wastes more water.

## Methodology

```text
 ISTAT + de Vries-Gao data
              |
              v
        One CSV table
              |
              v
     pandas inspection
              |
              v
 Regional water loss rates
              |
              v
 National distribution losses
              |
              v
 AI water consumption ranges
              |
              v
 Interpretation and limitations
```

### What the notebook visualizes

- **Water distribution losses by Italian region (2022):** loss percentages across 20 regions.
- **Estimated global AI water consumption (2025):** lower and upper estimates for direct cooling, indirect electricity-related consumption, and total operational consumption.

## Data

The analysis uses **[Italy Water Losses & Global AI Water Use](https://www.kaggle.com/datasets/lucalullo/italy-water-losses-global-ai-water-use)**, referenced in the original Kaggle notebook. The notebook describes its sources as ISTAT and Alex de Vries-Gao (*Patterns*, 2026).

| File | Contents |
|---|---|
| `water_data.csv` | Regional and national Italian water distribution loss indicators (21 observations) and global AI operational water consumption estimates (3 observations) |

The dataset file is not redistributed in this repository. Refer to Kaggle for the dataset and its terms of use.

## Repository structure

```text
italy-water-losses-global-ai-water-use-analysis/
├── README.md
├── italy-water-losses-global-ai-water-use-eda.ipynb
├── requirements.txt
└── .gitignore
```

The notebook is the **original Kaggle analysis**, kept unchanged. The repository adds documentation and dependency information without rewriting the analysis.

## Getting started

The original notebook was written for Kaggle and loads the dataset from:

```text
/kaggle/input/datasets/lucalullo/italy-water-losses-global-ai-water-use/
```

To run it locally:

1. Download `water_data.csv` from the linked Kaggle dataset.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Open `italy-water-losses-global-ai-water-use-eda.ipynb` in Jupyter.
4. Adjust the `pd.read_csv(...)` path to your local dataset location.

This path change is only necessary for local execution; the archived notebook itself is unchanged.

## Limitations

- The work is **descriptive exploratory analysis**, not a predictive or causal study.
- The indicators refer to different reporting years and geographic scales: Italy in 2022 and global AI in 2025.
- Italian distribution losses include physical and apparent losses, while AI figures represent modeled operational water consumption rather than measured waste.
- The AI figures are estimates, not direct measurements or statistical confidence intervals established by the notebook.
- The results should be interpreted separately and do **not** establish which activity wastes more water.

## Related work

This analysis complements my work on exploratory data analysis, tabular machine learning, from-scratch algorithms, and reproducible Python projects.

**[GitHub profile](https://github.com/lucalullo) · [Kaggle profile](https://www.kaggle.com/lucalullo)**

## Author

Created by [Luca Lullo](https://github.com/lucalullo).
