# Airbnb Data Cleaning Project

This project focuses on cleaning and preparing the Airbnb New York City dataset for analysis. The workflow is implemented in the Jupyter notebook and produces a cleaned CSV file ready for further exploratory data analysis or visualization.

## Project Objective

The main goal is to improve data quality by:
- handling missing values,
- converting data types where needed,
- identifying outliers in the price column,
- and exporting a cleaned dataset.

## Files in This Project

- `AB_NYC_2019.csv` — original Airbnb dataset
- `airbnb_analys.ipynb` — Jupyter notebook containing the full cleaning process
- `airbnb_cleaned.csv` — cleaned dataset generated from the notebook

## What the Notebook Does

The notebook performs the following steps:
1. Loads the dataset using pandas.
2. Checks for missing values and summarizes the data.
3. Removes rows with missing listing names.
4. Fills missing host names with `Unknown`.
5. Converts `last_review` into datetime format.
6. Fills missing review frequency values with `0`.
7. Analyzes price outliers using the IQR method.
8. Removes extreme outliers and saves the cleaned result as a CSV file.

## Requirements

To run the notebook, you need:
- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- seaborn
- matplotlib

You can install the required packages with:

```bash
pip install pandas seaborn matplotlib jupyter
```

## How to Run

1. Open the project folder.
2. Launch Jupyter Notebook:

```bash
jupyter notebook
```

3. Open `airbnb_analys.ipynb`.
4. Run all cells in order.

## Output

After running the notebook, the cleaned dataset will be saved as:
- `airbnb_cleaned.csv`

## Notes

This project is a beginner-friendly data cleaning task that demonstrates common preprocessing steps used in real-world data analysis projects.
