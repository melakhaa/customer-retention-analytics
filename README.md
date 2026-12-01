# Customer Retention and Promotional Effectiveness Analysis

A product and business analytics portfolio project using the transaction table from *dunnhumby — The Complete Journey*. It asks which households a grocery retailer should prioritize for a retention test. This is not Grab operational data.

## Key findings

- **83.1% (2,078 of 2,500)** of households with a full 30-day follow-up made another purchase within 30 days of their first observed purchase. This is not a new-customer retention rate.
- **287 households** had not made a qualifying purchase for 30–89 days at the end of the extract. They are a candidate audience for outreach, not confirmed churn.
- **6.1% of qualifying baskets** had a recorded coupon discount. That describes observed use, not campaign lift.

**Recommended next step:** Randomly assign eligible households in the 30–89-day group to one reminder or business as usual. Compare 30-day purchase rates and monitor opt-outs. This test is proposed, not completed.

## Repository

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
