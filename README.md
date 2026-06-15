# Qlik Sense Demo Repository

Sample datasets, load scripts, and step-by-step instructions for building a Qlik Sense demo app.

## Repo Structure

```
qlik-sense-demo/
├── data/                 # Sample datasets (CSV, Excel)
│   ├── retail_sample.csv
│   └── financial_kpi.csv
├── scripts/              # Qlik Sense load script snippets
│   └── 01_retail_load.qvs
├── screenshots/          # Dashboard screenshots
│   └── overview.png
├── docs/                 # Guides & tutorials
│   └── QLIK_SENSE_TRAINING.md
└── README.md
```

## Quick Start

1. Clone this repo
2. Open **Qlik Sense Desktop**
3. Create new app → **Add data** → select `data/retail_sample.csv`
4. Open **Data Load Editor** → paste contents of `scripts/01_retail_load.qvs`
5. Reload script → switch to **Sheet View** → build visualizations

## Finance Demo (Additional)

### Data
- **`data/financial_kpi.csv`**: Quarterly revenue, cost, gross profit, net margin, and P&L category.

### Load Script Snippet
```qlik
// Finance KPI data
LOAD
    period,
    revenue,
    cost,
    gross_profit,
    net_margin,
    "p&l_category",
    currency
FROM [data/financial_kpi.csv] (delimited (',') skip 1);
```

### Suggested Charts (Drag-and-Drop in Sheet View)

| Chart | Measures | Dimension | Insight |
|-------|----------|------------|---------|
| **Revenue Trend** | `Sum(revenue)` | `period` | Quarterly revenue growth |
| **Gross Profit Margin** | `Avg(net_margin)` | `period` | Margin trend over time |
| **Cost vs. Revenue** | `Sum(cost)`, `Sum(revenue)` | `period` | Visual gap shows profitability |
| **Profit by Category** | `Sum(gross_profit)` | `p&l_category` | Distribution of profit across categories |
| **Waterfall** | `Sum(revenue)`, `Sum(cost)`, `Sum(gross_profit)` | `period` | Contribution of each component |

## Prerequisites

- [Qlik Sense Desktop](https://www.qlik.com/sense-desktop) (free) or Qlik Sense Cloud trial

## Resources

- [Qlik Learning Portal](https://learning.qlik.com)
- [Qlik Help - Tutorials](https://help.qlik.com/en-US/sense/May2026/Content/Sense_Helpsites/Tutorials.htm)

---

[![Qlik Sense](https://img.shields.io/badge/Powered%20by-QlikSense-%23F05932?logo=qlik)](https://www.qlik.com)