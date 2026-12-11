# Iris Flower Dataset — Exploratory Data Analysis

A reproducible exploratory data analysis (EDA) of the classic Iris dataset, covering data-quality checks, descriptive statistics, class-balance review, univariate and multivariate visualization, and Pearson correlation analysis in a Jupyter notebook.

> **Scope note:** This repository contains a single analysis notebook (`Untitled.ipynb`) and the `Iris.csv` dataset. It does **not** contain shipping, terminal, or port-operations data, a trained model, or measured business outcomes. It is a domain-agnostic analytics exercise demonstrating a structured EDA workflow.

---

## Overview

**Problem.** Before any reporting, dashboard, or model can be trusted, a tabular dataset must be validated: Are values missing? Is the target balanced? What are the distributions? Which variables move together? This project performs that validation and exploration on a small, well-known classification dataset.

**Why it matters.** In operational analytics, unreliable inputs lead to unreliable decisions. The checks used here — missing-value auditing, descriptive profiling, class-balance verification, and correlation review — are the same foundational steps used to assess any structured dataset before it is used for decision support.

**What the project accomplishes.** The notebook loads 150 observations across three flower species, confirms the dataset has no missing values and is evenly balanced, summarizes the four numeric measurements, and produces a set of charts that expose feature distributions and the separation between species.

---

## Key Features

- **Dataset loading and inspection** with `pandas` (`read_csv`, `head`, `describe`).
- **Data-quality audit** — null-value counts for every column (all zero).
- **Class-distribution check** — `value_counts` and a count plot confirming 50 records per species.
- **De-duplication step** — `drop_duplicates(subset="Species")` produces a compact one-row-per-species view (see [Limitations](#limitations-and-future-improvements) for an important caveat).
- **Bivariate scatter plots** for sepal and petal measurements, colored by species.
- **Pair plot** of all four numeric features with species hue and per-feature density curves.
- **Pearson correlation matrix** and an annotated correlation heatmap.
- **Saved notebook outputs** — all figures are embedded in the notebook for review without re-execution.
- **Exported figure snapshots** — the notebook's output charts are also saved under `figures/` for quick review and documentation.

**Not implemented:** no predictive model, train/test split, hyperparameter tuning, accuracy metric, hypothesis test, or deployment pipeline.

---

## Technology Stack

| Layer | Tools / Libraries | Evidence |
|---|---|---|
| Language | Python 3.12.6 | Notebook `language_info` metadata |
| Data manipulation | `pandas` | Imported and used for loading, profiling, de-duplication, and correlation |
| Visualization | `seaborn`, `matplotlib` | Count plot, scatter plots, pair plot, heatmap |
| Environment | Jupyter Notebook / `ipykernel` | Notebook `kernelspec` metadata |
| Data format | CSV | `Iris.csv` |

> The notebook imports only `pandas`, `seaborn`, and `matplotlib`. No `scikit-learn`, NumPy, SciPy, SQL database, or web framework is used.

---

## Project Architecture / Workflow

```mermaid
flowchart LR
    A[Iris.csv<br/>150 rows x 6 columns] --> B[pandas read_csv]
    B --> C[Inspect: head + describe]
    C --> D[Quality checks:<br/>null counts + class counts]
    D --> E[One-row-per-species subset<br/>drop_duplicates(subset=Species)]
    E --> F[Visual exploration]
    F --> F1[Count plot]
    F --> F2[Sepal scatter]
    F --> F3[Petal scatter]
    F --> F4[Pair plot]
    B --> G[Pearson correlation]
    G --> G1[Printed matrix<br/>computed on 3-row subset]
    G --> G2[Annotated heatmap<br/>computed on full dataset]
    F4 --> H[Interpret distributions<br/>and species separation]
    G2 --> H
```

**Workflow in steps**

1. Load `Iris.csv` into a pandas DataFrame.
2. Inspect the first rows and compute descriptive statistics.
3. Audit missing values and class frequencies.
4. Create a de-duplicated, one-row-per-species DataFrame (`data`) for a compact view.
5. Generate exploratory charts: count plot, scatter plots, and a pair plot.
6. Compute Pearson correlations; display a matrix and an annotated heatmap.
7. Read feature distributions and species separation from the charts.

> **Reproducibility note:** the printed correlation table is computed from `data` (3 rows), while the heatmap is computed from the full `df` (150 rows). The two outputs therefore differ — see [Limitations](#limitations-and-future-improvements).

---

## Data Analysis / Methodology

### Data source and dataset characteristics

| Attribute | Value |
|---|---|
| File | `Iris.csv` |
| Observations | 150 |
| Columns | 6 (`Id`, 4 numeric measurements, `Species`) |
| Numeric features | `SepalLengthCm`, `SepalWidthCm`, `PetalLengthCm`, `PetalWidthCm` |
| Categorical feature | `Species` (`Iris-setosa`, `Iris-versicolor`, `Iris-virginica`) |
| Missing values | 0 in every column |
| Class balance | 50 / 50 / 50 |
| Duplicate rows | None detected in the CSV (150 unique IDs) |

### Data preprocessing and cleaning

- **Missing-value check:** `df.isnull().sum()`; every column returned `0`.
- **De-duplication:** `df.drop_duplicates(subset="Species")` retains only the first record of each species, producing a 3-row DataFrame named `data`.
- **No imputation, scaling, encoding, or outlier treatment** is performed — the dataset is already complete and numeric.
- No duplicate-row removal across all features is implemented.

### Exploratory analysis

- `df.describe()` for central tendency, spread, and range of the four measurements.
- `df.value_counts("Species")` and a count plot to verify class balance.
- Scatter plots for sepal length vs. sepal width and petal length vs. petal width.
- A full pair plot (all numeric feature pairs, species-colored, with density curves).

### Statistical methods

- **Pearson correlation** (`corr(method="pearson")`) to quantify linear relationships between numeric measurements.
- **No inferential statistics** (hypothesis tests, confidence intervals, ANOVA) are implemented.

### Visualization techniques

- Categorical count plot (class balance).
- Species-colored scatter plots (bivariate relationships).
- Pair plot with univariate density curves (multivariate overview).
- Annotated correlation heatmap.

### Predictive / analytical models

None. This is a descriptive analysis only; no model is trained, evaluated, or saved.

---

## Key Results and Insights

All figures below are taken directly from notebook outputs.

### 1. The dataset is complete and balanced

- 150 observations, 6 columns, **no missing values**.
- Three species with **50 records each**, confirmed by both `value_counts` and the count plot.

### 2. Descriptive statistics (full dataset)

| Feature | Mean | Std. Dev. | Min | Median | Max |
|---|---:|---:|---:|---:|---:|
| SepalLengthCm | 5.8433 | 0.8281 | 4.3 | 5.8 | 7.9 |
| SepalWidthCm | 3.0540 | 0.4336 | 2.0 | 3.0 | 4.4 |
| PetalLengthCm | 3.7587 | 1.7644 | 1.0 | 4.35 | 6.9 |
| PetalWidthCm | 1.1987 | 0.7632 | 0.1 | 1.3 | 2.5 |

Petal measurements show substantially more relative spread than sepal measurements, indicating greater variation across species.

### 3. Correlation structure (full-dataset heatmap)

| Pair | Pearson r |
|---|---:|
| PetalLengthCm ↔ PetalWidthCm | **0.96** |
| SepalLengthCm ↔ PetalLengthCm | **0.87** |
| SepalLengthCm ↔ PetalWidthCm | **0.82** |
| SepalLengthCm ↔ SepalWidthCm | −0.11 |
| SepalWidthCm ↔ PetalLengthCm | −0.42 |
| SepalWidthCm ↔ PetalWidthCm | −0.36 |

The petal measurements are strongly and positively correlated, while sepal width has a weak-to-moderate negative relationship with the petal dimensions. Correlation does not imply causation.

### 4. Species separation is visible in the visualizations

- In the **petal scatter plot**, `Iris-setosa` forms a compact cluster at small petal length and width, clearly separated from the other two species.
- `Iris-versicolor` and `Iris-virginica` overlap, but show a visible gradient toward larger petal dimensions.
- The **sepal scatter plot** shows considerably more overlap, indicating that sepal measurements alone separate the species less clearly.
- The pair plot makes the same pattern visible across all feature pairs, with the strongest separation along petal dimensions.

### 5. No model performance results

There are no accuracy, precision, recall, RMSE, or other model metrics in this repository because no model is implemented.

---

## Project Structure

```text
IrishFlowerEDA/
├── Iris.csv                              # Source dataset (150 rows, 6 columns)
├── Untitled.ipynb                        # Main EDA notebook
├── figures/                              # Chart snapshots extracted from notebook outputs
│   ├── species_count.png
│   ├── sepal_scatter.png
│   ├── petal_scatter.png
│   ├── pairplot.png
│   └── correlation_heatmap.png
├── .ipynb_checkpoints/
│   └── Untitled-checkpoint.ipynb         # Jupyter autosave copy (tracked in Git)
└── README.md                             # This document
```

> The notebook has a generic filename. There is no `requirements.txt`, `environment.yml`, `src/`, tests, or saved model artifacts.

---

## Installation and Setup

**Prerequisites:** Python 3.x (the notebook was authored with Python 3.12.6) and Jupyter.

```bash
python -m venv .venv
```

Activate the environment:

```bash
# Windows (Command Prompt / PowerShell)
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install the libraries imported by the notebook:

```bash
pip install pandas seaborn matplotlib jupyter
```

> There is no dependency lock file, so the exact package versions used during the original run are not documented (the notebook metadata records Python 3.12.6; the embedded figure metadata records Matplotlib 3.10.1).

---

## How to Run

1. Ensure `Iris.csv` and `Untitled.ipynb` remain in the **same directory** — the notebook loads the file with the relative path `"Iris.csv"`.
2. Launch Jupyter from the repository root:

```bash
jupyter notebook Untitled.ipynb
```

or:

```bash
jupyter lab Untitled.ipynb
```

3. Run the cells from top to bottom. All analyses and figures are produced in the notebook.

**Requirements for a successful run:** `Iris.csv` must be present in the working directory; no other input files or credentials are required.

---

## Screenshots / Visualizations

These figures are the charts produced by [`Untitled.ipynb`](Untitled.ipynb), saved as PNG snapshots in [`figures/`](figures/). They are not re-generated by a separate script.

| Visualization | File | Purpose |
|---|---|---|
| Species count plot | [`figures/species_count.png`](figures/species_count.png) | Confirm class balance |
| Sepal scatter plot | [`figures/sepal_scatter.png`](figures/sepal_scatter.png) | Sepal length vs. width by species |
| Petal scatter plot | [`figures/petal_scatter.png`](figures/petal_scatter.png) | Petal length vs. width by species |
| Pair plot | [`figures/pairplot.png`](figures/pairplot.png) | All numeric feature pairs with densities |
| Correlation heatmap | [`figures/correlation_heatmap.png`](figures/correlation_heatmap.png) | Annotated Pearson correlations |

### Species count plot — class balance

<img src="figures/species_count.png" alt="Count plot showing 50 records for each of the three Iris species" width="620">

### Sepal length vs. sepal width

<img src="figures/sepal_scatter.png" alt="Scatter plot of sepal length versus sepal width, colored by species" width="680">

### Petal length vs. petal width

<img src="figures/petal_scatter.png" alt="Scatter plot of petal length versus petal width, colored by species" width="680">

The petal scatter plot shows `Iris-setosa` as a well-separated cluster at small petal dimensions, while `Iris-versicolor` and `Iris-virginica` overlap but trend toward larger petals.

### Pair plot — all numeric features

<img src="figures/pairplot.png" alt="Seaborn pair plot of all four numeric features with species hue and density curves" width="760">

### Pearson correlation heatmap

<img src="figures/correlation_heatmap.png" alt="Annotated Pearson correlation heatmap of the four numeric measurements" width="620">

The heatmap shows a strong positive relationship between petal length and petal width (r = 0.96), and weak-to-moderate negative correlations for sepal width. See [Limitations](#limitations-and-future-improvements) regarding the separate printed correlation matrix computed on a 3-row subset.

---

## Limitations and Future Improvements

### Implemented limitations (verified)

- **Correlation computed on two different datasets.** The printed correlation matrix uses the 3-row `data` subset, producing values such as −0.999 for sepal length vs. sepal width. The heatmap uses the full 150-row `df` and shows different, more meaningful values (e.g., 0.96 for petal length vs. width). The printed matrix should not be interpreted as a full-sample result.
- **`drop_duplicates(subset="Species")` is not true de-duplication.** It keeps one row per species rather than removing duplicate observations; the dataset contains no full duplicate rows.
- **Purely descriptive.** No inferential statistics, predictive modeling, train/test evaluation, or feature-importance analysis.
- **No environment lock.** No `requirements.txt`, `environment.yml`, or pinned versions.
- **Notebook hygiene.** Generic filename, no narrative Markdown cells, many empty trailing cells, and a tracked `.ipynb_checkpoints` copy.
- **No domain data or business metrics.** The repository does not use shipping, terminal, or port-operations data, and reports no operational or financial impact.
- **Figures are static snapshots.** The PNGs in `figures/` were extracted from the notebook's saved outputs; re-running cells does not automatically update them.

### Reasonable future improvements (proposed, not implemented)

- Recompute the correlation matrix on the full 150-row dataset and remove or relabel the 3-row printed matrix.
- Replace the subset-based "de-duplication" with a full-row duplicate check.
- Add Markdown documentation to the notebook and rename it descriptively (e.g., `iris_eda.ipynb`).
- Add a pinned `requirements.txt` or `environment.yml` for reproducibility.
- Add formal statistical testing (e.g., ANOVA/Kruskal–Wallis) and a simple, cross-validated classification baseline if the goal expands beyond EDA.
- Add a script or notebook cell that exports figures to `figures/` automatically after execution.
- Adapt the same validation-and-profiling workflow to operational datasets (e.g., vessel turnaround, berth productivity, cargo throughput) — **none are included in this repository**.

---

## Author

**K. M. Ashfaque Rahaman**

- GitHub: [https://github.com/kmashfaque](https://github.com/kmashfaque)
- Repository: [https://github.com/kmashfaque/IrishFlowerEDA](https://github.com/kmashfaque/IrishFlowerEDA)
