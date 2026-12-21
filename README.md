# Predicting Passport Strength from Economic Indicators

Can a country's GDP per capita, employment ratio and tertiary education enrollment predict how many destinations its passport opens? Course project for ISYE 6740 (Computational Data Analysis), Georgia Tech, Spring 2025.

## Approach

- Merge Henley passport data with World Bank indicators for 2006-2022
- Compare linear regression, random forest and support vector regression
- Explore country groupings with PCA and k-means
- Flag unusual country-years with a Gaussian mixture model

## Results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear regression | 24.70 | 31.79 | 0.64 |
| SVR | 21.16 | 28.58 | 0.71 |
| Random forest | 14.60 | 22.51 | 0.82 |

The train/test split is random across country-years, so the same country can appear in both sets. Expect lower scores on countries the model has never seen.

## Data

- World Bank, World Development Indicators, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Files are unmodified downloads:
  - `data/GDP.csv`: The World Bank: GDP per capita (current US$): national accounts data from the World Bank and OECD
  - `data/employment.csv`: The World Bank: Employment to population ratio, 15+, total (%): modeled ILO estimate, International Labour Organization
  - `data/education.csv`: The World Bank: School enrollment, tertiary (% gross): UNESCO Institute for Statistics
- Henley Passport Index: **not included**. To run the notebook, supply `data/henleypassportindex.csv` with `COUNTRY`, `YEAR` and `ACCESS TO COUNTRIES` columns.

## Running it

`pip install -r requirements.txt`, add the Henley file, then run `passport_project.ipynb`.
