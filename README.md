# Missing Value Identification

Internship task — Veda Technology (Data Analytics Internship)

## Description
Identify missing values in a dataset and summarize where they occur.

## Objective
Learn basic missing-data inspection using Python and Pandas.

## Dataset
This uses the classic **Iris dataset** (bundled with scikit-learn), with a
**seeded, reproducible pattern of missing values injected** (`numpy` random
seed = 42) to simulate a real-world dataset with gaps.

> **Note:** The environment used to build this submission had no internet
> access, so the suggested Titanic dataset (which relies on a network
> download) couldn't be fetched. Iris was chosen instead since it's
> available offline, and missingness was deliberately injected so the
> exercise still involves real null-handling. The notebook is written
> generically — it will work unchanged on `titanic.csv` if you swap the
> input file, since Titanic naturally contains missing `Age`, `Cabin`, and
> `Embarked` values.

**Columns:** `sepal_length_cm`, `sepal_width_cm`, `petal_length_cm`,
`petal_width_cm`, `species` — 150 rows total.

## Approach / Key Steps
1. Loaded the dataset into a Pandas DataFrame.
2. Checked shape and dtypes with `df.info()`.
3. Counted nulls per column with `df.isnull().sum()` and converted to
   percentages.
4. Built a summary table (`missing_value_summary.csv`) with count and % missing
   per column.
5. Checked how many rows are affected by at least one missing value, and
   whether any rows are fully empty.
6. Visualized missing counts per column as a bar chart
   (`missing_values_chart.png`).
7. Did **not** remove any rows or columns — missingness was scattered across
   different records rather than concentrated, so dropping data wasn't
   justified (per the task's hint guide).

## Files in this repo
| File | Description |
|---|---|
| `iris_missing.csv` | Dataset used for the analysis (with injected missing values) |
| `missing_value_identification.ipynb` | Jupyter notebook with the full analysis |
| `missing_value_summary.csv` | Summary table: missing count & % per column |
| `missing_values_chart.png` | Bar chart of missing values by column |
| `README.md` | This file |

## Final Outcome / Findings
- 150 rows, 5 columns total.
- **34 rows (22.7%)** contain at least one missing value; **no row is
  completely empty**.
- Missing values by column:
  - `petal_width_cm`: 18 missing (12%) — most affected
  - `sepal_width_cm`: 12 missing (8%)
  - `sepal_length_cm`: 4 missing (2.67%)
  - `species`: 3 missing (2%)
  - `petal_length_cm`: 0 missing — complete
- Missingness is spread across different rows rather than clustered, so no
  data was dropped without justification.
- Suggested next step for a full project: impute per-column (median/mean for
  numeric fields, mode for the categorical `species` field), or use a
  model-based imputer, depending on how the analysis downstream is affected
  by leaving nulls in place.
