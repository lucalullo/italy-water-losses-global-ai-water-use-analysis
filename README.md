# Italy Water Losses & Global AI Water Use

An exploratory analysis of Italian drinking water distribution losses in 2022 and estimated global AI operational water consumption in 2025, keeping the two indicators separate.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) [![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/lucalullo/italy-water-losses-global-ai-water-use-eda)

[Kaggle notebook](https://www.kaggle.com/code/lucalullo/italy-water-losses-global-ai-water-use-eda) · [GitHub repository](https://github.com/lucalullo/italy-water-losses-global-ai-water-use-analysis) · [Original notebook](italy-water-losses-global-ai-water-use-eda.ipynb)

[![Italy reported 42.4% drinking water distribution losses in 2022. Global AI operational water consumption in 2025 is separately modeled at 312.5-764.6 billion liters; the measures are distinct.](project-infographic.png)](project-infographic.png)

[View full-size infographic](project-infographic.png)

## Overview

The notebook uses a single curated table with 24 observations and 14 columns. It combines Italian regional and national water distribution records and estimated direct cooling and indirect electricity-related AI water consumption. They describe different processes, years and geographic coverage.

## Methodology

- Separate 21 Italian observations (20 regions and national aggregate) from three global AI component/total estimates.
- Rank Italian regions by their 2022 water distribution loss rates.
- Read national water input, delivered volume, losses and the reported loss percentage.
- Visualize lower and upper global AI operational consumption estimates for direct cooling, indirect electricity and total.

```text
ISTAT + de Vries-Gao data
    → Separate 2022 Italy and 2025 global AI
    → Regional losses / component ranges
    → Interpret independently
```

## Observed results

**Italy - drinking water distribution (2022)**

| Indicator | Reported value |
| --- | ---: |
| Water entering networks | 8,000.4 billion liters |
| Water delivered | 4,612.2 billion liters |
| Distribution losses | 3,388.2 billion liters |
| Reported loss rate | 42.4% |
| Highest regional loss rate | Basilicata, 65.5% |
| Lowest regional loss rate | Emilia-Romagna, 29.7% |

**Global AI - modeled operational water consumption (2025)**

| Component | Lower estimate (billion liters) | Upper estimate (billion liters) |
| --- | ---: | ---: |
| Direct cooling | 32.2 | 78.9 |
| Indirect electricity | 280.3 | 685.7 |
| Total | 312.5 | 764.6 |

Indirect electricity-related consumption exceeds direct cooling at both estimate endpoints. The range is modeled, not a measured total or a statistical confidence interval derived here. The reported volumes and rate use rounded dataset values.

Evidence: saved cells 4, 6-7 and 9; the regional ranking is shown in cell 5. The two tables should not be used as a comparative ranking of waste.

## Getting started

### Requirements

Python 3, pandas, Matplotlib, Jupyter Notebook and IPython. The existing requirements file records the main dependencies without pinning versions.

For local study, install the main dependencies in a suitable Python environment:

```bash
python -m pip install -r requirements.txt
```

### Data and execution

Attach the [Italy Water Losses & Global AI Water Use dataset](https://www.kaggle.com/datasets/lucalullo/italy-water-losses-global-ai-water-use). The notebook attributes the indicators to ISTAT (2024) and Alex de Vries-Gao (*Patterns*, 2026).

The notebook reads `/kaggle/input/datasets/lucalullo/italy-water-losses-global-ai-water-use/water_data.csv`. The CSV covers both sets of indicators and is not included in the repository.

For the hosted environment, open the Kaggle notebook linked above. For local study, start Jupyter in the project directory:

```bash
jupyter notebook
```

Open [italy-water-losses-global-ai-water-use-eda.ipynb](italy-water-losses-global-ai-water-use-eda.ipynb). If paths, dependencies or runtime settings need adjustment, use a separate working copy. Keep the archived export unchanged.

## Repository structure

```text
italy-water-losses-global-ai-water-use-analysis/
├── README.md
├── project-infographic.png
├── italy-water-losses-global-ai-water-use-eda.ipynb
├── requirements.txt
└── .gitignore
```

## Documentation

- [Project infographic](project-infographic.png) - visual overview, results and interpretation.
- [Original notebook](italy-water-losses-global-ai-water-use-eda.ipynb) - archived implementation and saved outputs. Cell references in this README and infographic use one-based notebook positions, including Markdown cells. The Kaggle link may show a newer revision unless a specific version is linked.

## Limitations

- Distribution losses include physical and apparent losses; AI estimates describe modeled operational consumption, not waste.
- The two measures cover different geographic scopes and reporting years.
- The AI range is a model-based estimate reported in the source, not a confidence interval computed by this notebook.
- This descriptive analysis does not determine which activity wastes more water, quantify causal effects or forecast demand.

## Project status

Archived notebook experiment. The repository preserves the original Kaggle export, including its code, metadata and saved outputs. The documentation describes the archived run; it does not report a new experiment.

## Related projects

- [Global Emissions and Temperature](https://github.com/lucalullo/global-emissions-and-temperature-1950-2024)
- [Italian Justice System Workload](https://github.com/lucalullo/italian-justice-system-analysis)

## License

No repository-level license is specified. Third-party data and dependencies are subject to their respective terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
