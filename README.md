# Superstore Exploratory Data Analysis

Which products, regions, and customers make a retailer money, and which lose it? This notebook explores four years of Superstore orders in Python.

- **Tools:** Python (pandas, seaborn, Matplotlib, Plotly), Jupyter Notebook
- **Author:** Elizabeth Chin

## Data

`superstore_data.csv` is the Sample Superstore dataset, a practice dataset of US retail orders. It has 9,994 order lines and 21 columns covering January 2014 to December 2017, with no missing values or duplicate rows.

## Key findings

Overall, the store made **$286,397 in profit on $2.30 million in sales**, a 12.5% margin.

**Furniture sells well but barely makes money.** It brings in almost a third of sales but keeps only 2.5 cents of every dollar.

| Category | Sales | Profit | Margin |
|---|---|---|---|
| Technology | $836,154 | $145,455 | 17.4% |
| Furniture | $742,000 | $18,451 | 2.5% |
| Office Supplies | $719,047 | $122,491 | 17.0% |

**Three product lines lose money:** Tables (-$17,725), Bookcases (-$3,473), and Supplies (-$1,189). Copiers earn the most, at $55,618.

![Sales and profit by category and sub-category](images/sales-and-profit.png)

**The West leads and the Central region lags.** The West has the highest sales ($725,458) and profit ($108,418). The Central region outsells the South but earns less profit ($39,706 against $46,749).

**Sales climb at the end of the year.** September, November, and December are the strongest months, and November 2017 was the best of all at $118,448. Yearly sales grew from $484,247 in 2014 to $733,215 in 2017.

![Monthly sales, 2014 to 2017](images/monthly-sales.png)

**Consumers are half the business.** They account for 51% of sales, followed by Corporate (31%) and Home Office (19%). Average discounts are similar across all three, at 15% to 16%.

## What the notebook covers

1. Data checks: missing values, duplicates, and data types
2. Distributions of sales, quantity, discount, and profit
3. Sales and profit by category, sub-category, and region
4. Sales by month and year
5. Customer segments, discounts, and the top 10 customers

## Next steps

- Compare profit at different discount levels to see whether discounts explain the losses on Tables and Bookcases.
- Look at which states drive the Central region's low margin.

## Running the notebook

```
pip install "pandas<2" "numpy<2" seaborn matplotlib plotly jupyter
jupyter notebook SuperStore_EDA.ipynb
```

The notebook was written with Python 3.10. Two cells need a version of pandas older than 2.0.

## Files

| File | What it is |
|---|---|
| `SuperStore_EDA.ipynb` | Analysis and charts |
| `superstore_data.csv` | Order data |
