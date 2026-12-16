# Madrid Housing Data Analysis

Python notebooks for cleaning and exploring Madrid housing data.

## Architecture and features

The cleaning notebook processes `houses_Madrid.csv` and includes modeling exercises. `Madrid_Cleaned_data_EDA (1).ipynb` uses the included `Madrid_cleaned_data.csv` for plots and regression examples.

## Build and use

Start with the EDA notebook from the repository root. The cleaning notebook writes differently named outputs and is not wired to run as a single pipeline.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn plotly statsmodels
jupyter notebook
```
