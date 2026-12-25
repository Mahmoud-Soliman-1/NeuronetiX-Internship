# Movie Data Analysis

A Python notebook explores movie budgets, gross revenue, IMDb scores, genres, and release years.

## Question
How do recorded budgets and gross revenue vary, and how are they related to movie ratings and release year?

## Data
`1Task Dataset movie.csv` contains 4,916 rows and 28 columns, including budget, gross, genre, title year, and IMDb score. The upstream dataset source is not cited in the repository.

## Method
The notebook inspects missing values, fills numeric fields, checks IQR outliers in budget and gross, and charts relationships across numeric and categorical fields. It does not train a predictive model.

## Results
The saved notebook's IQR filtering step reduces the table from 4,916 to 3,680 rows. The notebook includes charts for budget and gross by year and for gross against IMDb score, movie duration, and budget.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## Files and run instructions
- [Notebook](<ABDELGHAFOR Task 1 (1- Movies).ipynb>)
- [Dataset](<1Task Dataset movie.csv>)

Open the notebook in Jupyter. Its input cell contains a local Windows path; update it to the CSV in this repository before running.
