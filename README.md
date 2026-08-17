# Car Specs & Pricing Dashboard (Excel)

**A messy 1,200-row car specs dataset, cleaned and turned into a dashboard you can slice.**

![Excel dashboard: KPI cards for car count, total value, average price, seats and torque, with engine-type slicers and charts for manufacturer mix, fuel type and performance](images/dashboard_full.png)

## Problem

The raw Kaggle specs dataset couldn't be aggregated as-supplied. Prices arrived in three incompatible forms â€” plain numbers (`1100000`), currency strings, and ranges (`$12,000-$15,000`). Engine capacity, horsepower, top speed and torque all carried their units inside the text (`3990 cc`, `70-85 hp`, `100 - 140 Nm`), so every numeric column was stored as text.

## What I did

Separated units from values across six columns, resolved the price ranges to single figures, standardised brand and model naming, and kept the original sheet intact beside the cleaned one so every transformation stays checkable. Built KPI cards, engine-type slicers, and charts for manufacturer mix, fuel-type preference and torque/performance comparison.

## What it showed

Figures below are recomputed from the cleaned sheet in this workbook:

| Metric | Value |
|---|---|
| Models in dataset | **1,211** |
| Combined list price | **$167,792,371** |
| Average list price | **$138,556.87** |
| Average seats | 4.85 |
| Average torque | 507.6 Nm |

Petrol still dominates at **868 of 1,211 models (72%)**, with electric at 95 and hybrid at 78 â€” so the dataset's price spread is driven by conventional performance cars, not by electrification. The slicers let the same KPI cards and charts re-scope to any brand or engine-type subset.

## Tools

Microsoft Excel â€” Power Query-style cleaning, pivot tables, KPI cards, slicers, dashboard layout

## Honest caveats

- **Self-directed skills practice. No client, no brief.** Built to practise cleaning inconsistent data and dashboard design.
- **Public Kaggle dataset** of car specifications.
- **"Combined list price" is the sum of list prices across 1,211 distinct models.** It is not revenue, sales, or the value of a real fleet â€” it is a dataset total, and reads as a large number only because it sums a catalogue.
- Prices are manufacturer list prices, not transaction prices, and carry no date.

---
**Haadi Yakubu** â€” Data Analyst Â· [LinkedIn](https://www.linkedin.com/in/haadi-yakubu)