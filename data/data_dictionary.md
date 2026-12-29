
# Data Dictionary

## Dataset Overview

- Business: Bloom Tea & Coffee (Fictional)
- Industry: Food and Beverage Retail
- Dataset Type: Synthetic
- Records: 1,000
- Columns: 10
- Period: January to June 2026
- Currency: Thai Baht (THB)
- Granularity: One product per order

## Column Definitions

| Column | Data Type | Description |
|---|---|---|
| order_id | String | Unique order identifier |
| order_date | Date | Transaction date |
| branch | String | Store branch |
| product | String | Product name |
| category | String | Product category |
| quantity | Integer | Units sold |
| unit_price | Numeric | Selling price per unit in THB |
| unit_cost | Numeric | Product cost per unit in THB |
| discount_pct | Numeric | Discount percentage from 0 to 100 |
| marketing_channel | String | Assigned sales acquisition channel |

## Calculated Metrics

- Gross Sales = Quantity * Unit Price
- Discount Amount = Gross Sales * Discount Percentage / 100
- Net Revenue = Gross Sales - Discount Amount
- COGS = Quantity * Unit Cost
- Gross Profit = Net Revenue - COGS
- Gross Margin = Gross Profit / Net Revenue * 100

## Limitations

This dataset is artificially generated for educational
and portfolio purposes.

It does not contain confidential business information
or real customer records.

Marketing expenditure and operating expenses are not
included. Therefore, marketing ROI and net profit
cannot be calculated from this dataset alone.

Channel assignments do not establish causal marketing
effectiveness.

