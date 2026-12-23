# UAE Retail Sales Dashboard (Excel)

![Dashboard](UAE_Retail_Sales_Dashboard.png)

## Problem

A retail chain with 11 stores across the UAE plus an online store needs to see how 2025 compares with 2024, which emirates and categories drive growth, and what heavy discounting does to margin.

## Data

Simulated dataset of about 25,000 orders across 2024 and 2025, covering 16 products in 4 categories. No real company data.

## What I built

A formula-driven dashboard that updates when the data changes.

| Part | How |
|------|-----|
| Emirate filter | Data validation dropdown, including an Online option for the web store; SUMIFS criteria switch with IF and wildcards |
| KPI tiles | Revenue, growth vs last year, profit, margin, average order value |
| Monthly trend | Revenue by month, 2025 against 2024 |
| Category view | Revenue and profit by category |
| Location view | Revenue by emirate and online, 2024 vs 2025 |
| Discount analysis | Average discount and margin by month, with colour scales and data bars |

## Key insights

Revenue grew 17% in 2025 to about AED 9.6M. Dubai is the largest market at about AED 4.2M and grew about 20%. Online grew about 15% and is the second biggest channel. Electronics brings in the most revenue. November and December carry the highest discounts (around 8%) and the lowest margins (about 38% vs 42% in other months), so the seasonal sales trade margin for volume. Ajman and Ras Al Khaimah grew only about 4 to 5%, which makes them candidates for a closer look.

## Files

`UAE_Retail_Sales_Dashboard.xlsx` contains the Dashboard, Calc and Sales sheets. Pick an emirate in the yellow cell on the Dashboard sheet.
