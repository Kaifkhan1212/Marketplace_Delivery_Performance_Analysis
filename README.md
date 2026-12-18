# Marketplace Delivery Performance Analysis (May 2026)

Analysis of May 2026 marketplace order deliveries to clean raw SLA logs, measure actual vs. promised transit times, and compare on-time delivery performance across couriers.

## Folder Structure

- `data/` - raw CSV dataset (`task1_marketplace_delivery_sla_raw.csv`)
- `notebooks/` - main analysis notebook (`delivery_sla_analysis.ipynb`)
- `outputs/` - cleaned dataset, data quality report, courier summary CSV, and charts in `outputs/charts/`

## Setup and Run

Install the required packages:

```bash
pip install -r requirements.txt
```

Open and run the notebook:

```bash
jupyter notebook notebooks/delivery_sla_analysis.ipynb
```
