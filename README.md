# Customer Segmentation Analysis

This repository contains a data analysis and customer segmentation project using iFood order data. The analysis includes data cleaning, exploratory data analysis (EDA), feature engineering, and clustering to identify customer segments. Results are presented in a Jupyter Notebook and a Tableau workbook.

---

## Table of Contents

- Project overview
- File structure
- Data description
- Environment & requirements
- Setup
- Usage
- Reproducing the analysis
- Outputs
- Contributing
- License & contact

---

## Project overview

This project explores customer behavior and segments customers based on ordering patterns. Goals include:

- Clean and prepare transactional data
- Explore customer-level features (frequency, recency, monetary, preferences)
- Create stable customer segments using clustering
- Provide reproducible analysis and visualizations

## File structure

- File/ifood_df.csv — original dataset (source CSV)
- File/ifood_df_clean.csv — cleaned dataset used for modeling
- Python/CustomerSegmentationAnalysis.ipynb — primary analysis notebook (cleaning, EDA, clustering)
- Tableau/CustomerSegmentationAnalysis.twbx — Tableau workbook with visualizations
- Screenshot/ — supporting screenshots and visual outputs

## Data description

The repository contains iFood order data in `File/`. The cleaned dataset `ifood_df_clean.csv` is the version used in the notebook. Column names and types can be inspected in the notebook; the cleaning and feature engineering steps are implemented in `Python/CustomerSegmentationAnalysis.ipynb`.

If you want to inspect the raw files quickly:

```bash
python - <<'PY'
import pandas as pd
df = pd.read_csv('File/ifood_df_clean.csv')
print(df.info())
print(df.head())
PY
```

## Environment & requirements

- Python 3.8 or newer
- Recommended libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `jupyterlab` or `notebook`.

You can create a virtual environment and install typical dependencies:

```bash
python -m venv .venv
.
.venv\Scripts\activate   # Windows
pip install --upgrade pip
pip install pandas numpy scikit-learn matplotlib seaborn jupyterlab
```

If you prefer, create a `requirements.txt` from the notebook environment and use `pip install -r requirements.txt`.

## Setup

1. Clone or open this repository in VS Code or your preferred IDE.
2. Ensure the `File/` folder contains the CSV files (`ifood_df.csv` and `ifood_df_clean.csv`).
3. Create and activate a virtual environment (see Environment & requirements).
4. Start JupyterLab or Jupyter Notebook:

```bash
jupyter lab
# or
jupyter notebook
```

## Usage

Open `Python/CustomerSegmentationAnalysis.ipynb` and run the cells in order. The notebook includes sections for:

- Loading the cleaned data
- Data quality checks
- Exploratory visualizations
- Feature engineering for customer-level metrics
- Clustering and segment profiling

The notebook is self-contained with comments and cell headings describing each step. If you want to re-run the entire pipeline from raw data, follow the "Data cleaning" section at the top of the notebook.

## Reproducing the analysis

1. Ensure raw CSVs are in `File/` and dependencies are installed.
2. Open the notebook and run all cells (Kernel → Restart & Run All).
3. Optional: export cluster assignments to CSV:

```python
df.to_csv('File/ifood_with_segments.csv', index=False)
```

## Outputs

- Visualizations are in the notebook and `Screenshot/`.
- The Tableau workbook `Tableau/CustomerSegmentationAnalysis.twbx` contains interactive dashboards built from the cleaned dataset and cluster outputs.

## Contributing

If you want to contribute or extend the analysis:

- Open an issue with proposed changes or enhancements.
- Fork the repo and submit a pull request with clear descriptions of added analyses.

## License & contact

This project is provided under the MIT License by the analysis author. For questions or collaboration, contact the repository owner.

---

If you'd like, I can also:

- Add a `requirements.txt` with detected packages
- Create a simple script to export cluster results
- Commit the README and open a PR
