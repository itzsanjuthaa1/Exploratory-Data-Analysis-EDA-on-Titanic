# Titanic Exploratory Data Analysis (EDA)

An introductory Data Science & AI project exploring Titanic passenger survival using Python and Pandas.

## Objectives
- Inspect data using `head()`, `info()` and `describe()`.
- Detect and handle missing values and duplicate rows.
- Use `groupby()` and `agg()` to compare survival rates and other statistics.
- Visualize findings using Matplotlib.

## Repository contents
| File | Description |
| --- | --- |
| `Titanic_EDA.ipynb` | Executed notebook with explanations, code, tables and plots |
| `titanic.csv` | Classic Titanic training-format dataset (891 rows, 12 columns) |
| `requirements.txt` | Python dependencies |

## Run locally
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `Titanic_EDA.ipynb` and select Run All. Keep the CSV in the same directory as the notebook.

For Google Colab, upload the notebook and `titanic.csv` to the same runtime working directory, then run all cells.

## Data cleaning
- Checked exact duplicates and passenger ID uniqueness.
- Filled 177 missing ages with the median and 2 missing embarkation ports with the mode.
- Dropped Cabin (687 missing values) from the cleaned analysis.
- Used observed ages only for age-group analysis.

## Results
| Group | Survival rate |
| --- | ---: |
| Overall | 38.38% |
| Female | 74.20% |
| Male | 18.89% |
| First class | 62.96% |
| Second class | 47.28% |
| Third class | 24.24% |

These are descriptive associations rather than causal conclusions.

## Dataset
The bundled CSV is the classic Titanic training-format data obtained from the Gradio package's sample data. The related public challenge is [Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data). Check the original dataset's applicable terms before redistributing it publicly.

## Learning outcome
Data inspection, data cleaning, grouping, aggregation, visualization and interpretation using Pandas.
