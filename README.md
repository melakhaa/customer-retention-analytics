# Customer Retention and Promotional Effectiveness Analysis

A product and business analytics portfolio project using the transaction table from *dunnhumby — The Complete Journey*. It asks which households a grocery retailer should prioritize for a retention test. This is not Grab operational data.

| Path | Purpose |
| --- | --- |
| [`customer_retention_analysis.ipynb`](customer_retention_analysis.ipynb) | Six-step workflow from defining the problem to making recommendations. Includes pandas analysis and independent SQLite KPI checks. |
| `customer_analysis.xlsx` | Locally generated Excel analysis and interactive dashboard. See the [dashboard notes](dashboard/README.md). |
| `data/raw/` and `data/processed/` | Original inputs and local SQLite output. Data files are ignored by Git. |

## Run locally

Put the supplied `transaction_data.csv` in `data/raw/`, then run all notebook cells from top to bottom:

```sh
python -m pip install -r requirements.txt
jupyter notebook customer_retention_analysis.ipynb
```

The notebook regenerates the SQLite basket table using Python's built-in `sqlite3` and writes the workbook using XlsxWriter. Copy the workbook first if you want to keep manual edits. No database server is needed.

The supplied file has no product category, campaign assignment, or offer exposure data. Coupon-discount share describes what was recorded on qualifying baskets; it is not redemption rate, lift, or ROI. Keep raw data and generated outputs local until the release's sharing terms are verified.
