# Data

Synthetic training data for the Flipkart order-support capstone. All orders, customers, refunds and complaints are fictional; the files are **not** real Flipkart data.

| File | Raw rows | Unique key | Why it is “dirty” |
|---|---:|---|---|
| `orders.csv` | 1,624 | 1,600 `order_id` | 24 duplicate IDs, 12 status-label variants, 3 text date columns, 492 missing actual delivery dates |
| `refunds.xlsx` | 1,371 | 1,350 `refund_id` | 21 duplicate IDs, 6 status-label variants |
| `customer_complaints.json` | 1,525 | 1,500 `complaint_id` | 25 duplicate IDs, 6 status-label variants, 14 complaint-type variants |

- **Source:** supplied with the student starter notebook for the capstone brief.
- **Coverage:** order dates from 1 Jan 2026 to 19 Aug 2026.
- **Grain:** one row per order, refund request or complaint respectively.
- **Schema and derived fields:** see the main [README](../README.md#data-dictionary).

The raw exports are kept in this folder (rather than a pre-cleaned copy) so the notebook’s audit, cleaning and reconciliation steps can be reproduced end to end.
