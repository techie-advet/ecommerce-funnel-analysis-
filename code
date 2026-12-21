"""E-commerce funnel, cohort retention and revenue leakage analysis (Olist data).

Run:  python analysis.py            (downloads the data into ./data on first run)
"""
import urllib.request
from pathlib import Path

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns

DATA = Path("data")
IMG = Path("images")
BASE = "https://raw.githubusercontent.com/olist/work-at-olist-data/master/datasets/"


def load(name, **kwargs):
    path = DATA / f"olist_{name}_dataset.csv"
    if not path.exists():
        DATA.mkdir(exist_ok=True)
        urllib.request.urlretrieve(BASE + path.name, path)
    return pd.read_csv(path, **kwargs)


IMG.mkdir(exist_ok=True)
dates = ["order_purchase_timestamp", "order_approved_at",
         "order_delivered_carrier_date", "order_delivered_customer_date"]
orders = load("orders", parse_dates=dates)
items = load("order_items")
customers = load("customers")

# Order value = item prices + freight (orders without items count as 0)
value = items.assign(v=items.price + items.freight_value).groupby("order_id").v.sum()
orders["value"] = orders.order_id.map(value).fillna(0)

# 1. Fulfilment funnel: each step also requires all earlier steps
steps = {"Purchased": pd.Series(True, index=orders.index)}
for label, col in zip(["Approved", "Shipped", "Delivered"], dates[1:]):
    steps[label] = list(steps.values())[-1] & orders[col].notna()
funnel = pd.Series({k: v.sum() for k, v in steps.items()})
print("FUNNEL\n", funnel, "\n", (funnel / funnel.iloc[0] * 100).round(2), sep="")

plt.figure(figsize=(8, 4))
ax = sns.barplot(x=funnel.values, y=funnel.index, color="#2b6cb0")
ax.bar_label(ax.containers[0], labels=[f"{v:,} ({v / funnel.iloc[0]:.1%})" for v in funnel], padding=4)
ax.set_xlim(0, funnel.max() * 1.25)
ax.set_title("Order fulfilment funnel")
plt.tight_layout()
plt.savefig(IMG / "funnel.png", dpi=150)
plt.close()

# 2. Cohort retention: customer_unique_id identifies a person across orders
o = orders.merge(customers[["customer_id", "customer_unique_id"]], on="customer_id")
o = o[~o.order_status.isin(["canceled", "unavailable"])].copy()
o["month"] = o.order_purchase_timestamp.dt.to_period("M")
o["cohort"] = o.groupby("customer_unique_id").month.transform("min")
o["age"] = (o.month - o.cohort).apply(lambda d: d.n)
per_customer = o.groupby("customer_unique_id").order_id.nunique()
repeat_rate = (per_customer > 1).mean()
print(f"\nCUSTOMERS {len(per_customer):,}  REPEAT RATE {repeat_rate:.2%}")

counts = o.groupby(["cohort", "age"]).customer_unique_id.nunique().unstack(fill_value=0)
counts = counts.loc["2017-01":"2018-02", range(0, 7)]   # cohorts with 6 full months of follow-up
retention = counts.div(counts[0], axis=0) * 100
overall = counts.sum() / counts[0].sum() * 100
print("RETENTION % by month after first purchase\n", overall.round(2), sep="")

plt.figure(figsize=(9, 6))
sns.heatmap(retention[range(1, 7)], annot=True, fmt=".2f", cmap="Blues")
plt.title("Customers who order again, by cohort (%)")
plt.xlabel("Months after first purchase")
plt.ylabel("First purchase month")
plt.tight_layout()
plt.savefig(IMG / "cohort_retention.png", dpi=150)
plt.close()

# 3. Revenue leakage: order value on cancelled or unavailable orders
lost = orders[orders.order_status.isin(["canceled", "unavailable"])]
total = orders.value.sum()
by_status = lost.groupby("order_status").agg(orders=("order_id", "count"), value=("value", "sum"))
print(f"\nTOTAL ORDER VALUE R$ {total:,.2f}")
print("LEAKAGE\n", by_status, sep="")
print(f"Lost R$ {lost.value.sum():,.2f} = {lost.value.sum() / total:.2%} of order value, {len(lost):,} orders")
print(f"Lost orders with no item rows (value unknown): {(lost.value == 0).sum():,}")

# 4. Late deliveries
d = orders[orders.order_status.eq("delivered")].dropna(subset=["order_delivered_customer_date"]).copy()
d["late"] = d.order_delivered_customer_date.dt.normalize() > pd.to_datetime(d.order_estimated_delivery_date)
print(f"\nLATE DELIVERIES {d.late.sum():,} of {len(d):,} = {d.late.mean():.2%}")

monthly = lost.groupby(lost.order_purchase_timestamp.dt.to_period("M")).value.sum().loc["2017-01":"2018-08"]
plt.figure(figsize=(10, 4))
plt.bar(monthly.index.astype(str), monthly.values, color="#c53030")
plt.xticks(rotation=60)
plt.title("Value of cancelled and unavailable orders by month (R$)")
plt.tight_layout()
plt.savefig(IMG / "revenue_leakage.png", dpi=150)
plt.close()
