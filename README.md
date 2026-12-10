# Orders Dataset - Exploratory Data Analysis (EDA)

> **Headline:** Order value is falling about 10% year over year, and 41% of all order value sits in
> Cancelled or Returned orders.

Project 2 of the DecodeLabs Data Analytics Industrial Training Kit (Batch 2026).

![EDA dashboard](images/dashboard.png)

## 1. Problem statement
What do the cleaned e-commerce orders look like? How big are the orders, which products and channels drive
value, is the business growing or shrinking, and are there unusual orders worth investigating?

## 2. Methodology
Input -> Process -> Output:

| Stage | What was done |
|---|---|
| **Input** | `data/cleaned_dataset.xlsx` - 1,200 orders, 14 columns, Jan 2023 - Jun 2025 (output of Project 1: Data Cleaning) |
| **Process** | Data-quality checks, descriptive statistics (count, mean, median, std, quartiles, skew), distribution analysis, IQR and Z-score outlier tests, monthly/yearly trend analysis, correlation analysis |
| **Output** | Key findings, recommendations and a summary dashboard (last cell of the notebook) |

Data quality: 0 missing values, 0 duplicate Order IDs, and `TotalPrice = Quantity x UnitPrice` holds for every row.

## 3. Key findings
1. **Orders are right-skewed.** Mean order value is 1,054 but the median is 824, so the median is the better
   "typical order" figure. Total order value is 1,264,762.
2. **41% of value is at risk.** Cancelled + Returned orders are 41.4% of orders and 519,674 (41.1%) of order value.
3. **Order value is declining.** Jan-Jun order value fell 10.3% in 2024 and 9.8% in 2025 versus the same
   months a year earlier.
4. **Outliers are genuine, not errors.** 8 high-value orders exceed the IQR limit (3,330). All are quantity 5 at a
   high unit price.
5. **No product dominates.** Each product has 156-181 orders. Chair has the highest total value (195,620),
   Laptop the highest average order (1,111), and Phone the lowest total value (151,722).
6. **Coupons barely matter.** The best and worst coupon codes differ by only 3.3% in average order value.
7. **Drivers of order value:** `TotalPrice` correlates with `UnitPrice` (0.72) and `Quantity` (0.62). Correlation is
   not causation - `TotalPrice` is simply their product.
8. **Marketing channels:** Instagram brings the most order value, Referral the least.

> Note: category splits (status, payment, product) are almost perfectly even, which suggests the dataset
> may be synthetic. Treat the business conclusions accordingly.

## 4. Recommendations
1. Investigate why orders are cancelled or returned (stock, payment failures, product quality) - the biggest lever.
2. Review acquisition and retention to reverse the year-over-year decline.
3. Test whether coupon discounts are worth their cost, since they do not lift basket size.
4. Reallocate marketing effort gradually towards Instagram and Email, and track the effect.
5. Check pricing, visibility and stock for Phone, the lowest-value product.
6. Keep a fraud/VIP review on the high-value outlier orders.

## 5. Repository structure
```
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── cleaned_dataset.xlsx     # cleaned dataset (Project 1 output)
├── notebooks/
│   └── eda.ipynb                # full EDA + summary dashboard (last cell)
└── images/
    └── dashboard.png            # dashboard export used in this README
```

## 6. How to run
**Google Colab:** open `notebooks/eda.ipynb` from GitHub, run all cells, and upload
`cleaned_dataset.xlsx` when prompted.

**Locally:**
```bash
pip install -r requirements.txt
jupyter notebook notebooks/eda.ipynb
```

## 7. Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter / Google Colab.
