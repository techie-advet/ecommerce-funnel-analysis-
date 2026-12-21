E-Commerce Funnel, Cohort Retention & Revenue Leakage Diagnostic
Analysis of 99,441 orders from Olist, a Brazilian e-commerce marketplace, using Python (pandas, Matplotlib, Seaborn).
Questions
Where do orders drop out between purchase and delivery?
Do customers come back?
How much order value is lost to cancelled or unavailable orders?
Findings
Funnel: 99.8% of orders were approved, 98.2% shipped and 97.0% delivered.
Retention: only 3.0% of 94,990 customers ordered more than once. Under 0.5% ordered again in any single month after the first.
Leakage: 1,234 orders were cancelled or unavailable, with R$108,026 of recorded value (0.68%). 767 of them have no item rows, so the true loss is likely higher.
Delivery: 6.8% of delivered orders arrived after the estimated date.
Suggestions
Test a follow-up offer after the first delivery, since retention is the largest gap.
Record the value of unavailable orders so that leakage can be measured fully.
![Funnel](images/funnel.png)
![Cohort retention](images/cohort_retention.png)
![Revenue leakage](images/revenue_leakage.png)
Run it
    pip install -r requirements.txt
    python analysis.py

Data and limits
Source: sample data published by Olist at https://github.com/olist/work-at-olist-data (downloaded by the script, not stored here).
The data has no browsing or cart events, so the funnel starts at purchase.
Funnel counts use recorded timestamps. Recent orders may still have been in progress.
