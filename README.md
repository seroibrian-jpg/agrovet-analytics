# Agrovet Analytics: From Messy Records to Decisions

> **All data in this project is SIMULATED.** The shop, customers and transactions are computer-generated for practice and demonstration. Nothing here describes a real business or real people.

I'm **Seroi Kibet Brian**, a final-year Data Science student at JKUAT (Karen Campus). This project shows how a small agrovet's raw, messy records can be cleaned, analysed and turned into decisions an owner can act on, plus two Excel trackers the owner can run alone.

**Contact:** [seroibrian@gmail.com] | [0745472816] | [https://www.linkedin.com/in/brian-seroi-280a58397/]

---

## The business problem

Most agrovets keep records in notebooks and M-Pesa statements. Owners struggle to answer simple questions:

- Which products actually make profit (not just sales)?
- How much stock is expiring or not selling?
- Did we run out of anything during the busy season?
- Who owes us money, and for how long?

## What's in this repository

```
agrovet-analytics/
├── README.md
├── data/
│   ├── raw/          simulated CSV tables + a messy "notebook" file (Oct 2026)
│   └── clean/        outputs of the notebooks
├── notebooks/
│   ├── 00_load_data.ipynb
│   ├── 01_clean_messy_notebook.ipynb
│   ├── 02_data_checks_and_prep.ipynb
│   ├── 03_sales_and_profit.ipynb
│   ├── 04_stock_and_expiry.ipynb
│   ├── 05_credit_and_customers.ipynb
│   └── 06_export_for_powerbi.ipynb
├── dashboard/        Power BI file, PDF export and screenshots
├── trackers/         credit tracker and stock & expiry tracker (Excel, demo data)
└── report/           one-page business review for the owner
```

## Headline findings (simulated shop, Nov 2025 to Oct 2026)

| # | Finding | In shillings |
|---|---|---|
| 1 | Feeds are 48% of sales but only 28% of gross profit | Feed margins are 7 to 8% |
| 2 | Discounts are given where margins are thinnest | KES 60,689, about 85% on feeds and fertilizers |
| 3 | Stock is expiring on the shelf | KES 223,179 expired, about KES 94,168 more likely to expire unsold |
| 4 | Fertilizer ran out in the planting season | 85 days with no delivery; estimated lost sales KES 211,000 to 475,000 |
| 5 | Credit is ageing | KES 266,688 owed, 29% over 90 days; 3 high-risk customers owe KES 47,494 |

Also: sales of KES 16.56M, gross profit KES 2.27M (13.7%), and a stock count KES 36,465 short.

## What I did

1. **Data cleaning.** Turned a 457-row messy notebook (six date formats, misspelt and abbreviated items, duplicates, missing amounts, typos) into 437 clean sales lines, then checked it against an answer key:

   | Check | Result |
   |---|---|
   | Dates, products, quantities | 100% correct |
   | Customers | 98.9% (5 ambiguous names deliberately left blank, not guessed) |
   | Amounts exact | 99.3% |
   | Total sales | within 0.03% of the true figure |

2. **Validation.** Checked all seven tables for duplicate IDs, orphan keys and totals that reconcile before analysing anything.
3. **Analysis.** Sales and profit (using the actual monthly purchase cost), weekday and hour patterns, seasonality, discounts, stock-outs and lost-sales estimates, expiry risk, slow movers, stock-count shrinkage, reorder levels, credit ageing and customer risk.
4. **Dashboard.** Three-page Power BI report (Overview, Stock, Credit) built on a small data model with a calendar table and DAX measures. Every headline number was reconciled to the notebooks.
5. **Trackers.** A credit tracker and a stock and expiry tracker in Excel, using `SUMIFS`, `INDEX/MATCH`, named ranges, drop-downs and conditional formatting, tested against the notebook results.

## Skills demonstrated

Python (pandas, matplotlib), data cleaning and fuzzy matching, data validation, exploratory analysis, business metrics (gross margin, stock cover, FIFO debt ageing), Power BI (data modelling, DAX), Excel modelling, and writing findings in plain language.

## Methods and assumptions (please read)

- **Gross profit** = sales minus the cost of goods sold. It excludes rent, wages and other running costs.
- **Cost of goods** uses the average purchase cost in the month of sale (nearest purchase if none that month).
- **Debt ageing** assumes payments clear the oldest debt first (FIFO). Balances brought forward count as over 90 days.
- **Risk rules:** HIGH RISK means at least KES 500 older than 90 days and no payment for more than 90 days; WATCH means old debt or 80%+ of the credit limit used. These are my assumptions and can be changed.
- **Lost sales from stock-outs** are estimates from sales before and after each stock-out, shown as a low and a high figure.
- **"Likely to expire unsold"** compares each batch's expiry date with the product's recent daily sales (oldest expiry assumed sold first) and assumes that rate continues.
- **Reorder levels** assume a 3-day lead time and a 4-day order cycle (assumptions to confirm with a real owner).
- Only **one year** of data: seasonal patterns need a second year to confirm.

## How to run it

1. Clone the repository and install: `pip install pandas matplotlib openpyxl jupyter`
2. Put the CSV files in `data/raw/` and set the `DATA` path in the first cell of each notebook.
3. Run the notebooks in order (00 to 06). Notebook 01 expects `messy_notebook_oct2026.csv`.
4. Open the dashboard in Power BI Desktop (Windows) and point it at `powerbi_data.xlsx` if it asks for the file location.

## What I would do for a real shop

Start with the credit book (usually the quickest win), add stock and expiry tracking, then send a short monthly report. See the case study in `report/`.

## Licence and data note

Code and workbooks are shared for portfolio purposes. All data is simulated. If you use real customer data, keep it private and follow the Kenya Data Protection Act (2019).
