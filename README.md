# House Price Analysis: Data Wrangling & EDA

Exploratory data analysis of 1,460 residential home sales in Ames, Iowa, covering data cleaning, missing-value handling, and neighbourhood-level price analysis.

## Objective
Understand which factors drive house prices and prepare the data for further analysis.

## Dataset
- `house_data.csv`: 1,460 rows × 81 columns (Ames Housing data)
- Key columns: `SalePrice`, `GrLivArea`, `OverallQual`, `YearBuilt`, `Neighborhood`

## What I Did
- **NumPy basics:** mean, median, standard deviation, min and max of `SalePrice`
- **EDA:** histogram, scatter plot, and count plot
- **Subsetting & filtering:** high-quality homes, homes built after 2000, homes over $300k, NAmes neighbourhood
- **Missing data:** identified columns with over 100 missing values and dropped `PoolQC`, `MiscFeature`, `Fence`
- **Imputation:** median (`LotFrontage`), linear interpolation (`GarageYrBlt`), mode (`MasVnrType`)
- **Aggregation:** average price and max living area by neighbourhood
- **Bonus:** created `PricePerSqFt`, found the top 5 homes, boxplot by neighbourhood

## Key Findings
- `SalePrice` is right-skewed: the mean is higher than the median because of a few luxury homes
- Living area and sale price have a clear positive relationship
- Most homes are rated 5–7 in overall quality; only 229 homes are rated above 7
- About 25% of homes (364) were built after 2000
- NoRidge, NridgHt and StoneBr have the highest average sale prices, while IDOTRR and MeadowV have the lowest
- NridgHt and StoneBr also lead on median price per square foot

## Tools
Python, NumPy, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## How to Run
1. Clone the repo
2. `pip install -r requirements.txt`
3. Open `house_price_eda.ipynb` and run all cells

## Author
Fisayo Sangolade | [LinkedIn](https://www.linkedin.com/in/fisayosangolade)
