# Flipkart Order Issue Resolution & Customer Support Analytics

**A reproducible pandas workflow that turns three messy operational exports into one triage-ready order table.**

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)](notebooks/flipkart_support_analytics.ipynb)
![MIT License](https://img.shields.io/badge/License-MIT-2ea44f)

> **Data note:** This is a portfolio/capstone project built on **synthetic training data**. It is not real Flipkart customer data, and this project is not affiliated with Flipkart.

---

## Why this project exists

Order Support Operations works from three disconnected exports: orders, refunds and customer complaints. Answering a simple question — *which orders need attention first?* — means matching IDs by hand, reconciling inconsistent status labels and guessing at missing delivery dates.

This project builds the missing layer: **one trusted row per order**, with delivery reliability, refund exposure and complaint history already joined together, plus a transparent priority queue that a support supervisor can explain and act on.

**Scope:** 4,520 raw records → 1,600 cleaned orders → 234 High-priority cases.

---

## At a glance

| Metric | Result |
|---|---|
| Orders analysed | **1,600** (from 1,624 raw rows; 24 duplicates removed) |
| Customers / cities / categories | **673 / 12 / 8** |
| Order value | **₹5.04 Cr** |
| Refunds requested | **₹1.51 Cr**; 47.6% still pending or failed |
| Measurable deliveries | **1,113**; 58.5% arrived after the promised date |
| Complaints | **1,500**; 58.7% unresolved |
| High-priority queue | **234 orders (14.6%)** holding 142 open complaints |

<p align="center"><img src="reports/figures/01_operations_snapshot.png" alt="Operations snapshot: order status mix and order value by category" width="880"></p>

---

## Approach

```mermaid
flowchart LR
    O[orders.csv] --> C1[Clean orders]
    R[refunds.xlsx] --> C2[Clean refunds]
    P[customer_complaints.json] --> C3[Clean complaints]
    C1 --> M[Order-level rollup]
    C2 --> M
    C3 --> M
    M --> T[3-signal triage]
    T --> X[CSV + Excel + charts]
```

1. **Audit** volumes, duplicate keys, missing values and label variants.
2. **Clean** each source independently: dedupe by its own ID, normalise statuses, parse dates and amounts.
3. **Roll up** refunds and complaints to one row per `order_id` — a single order may legitimately have several issues.
4. **Join defensively** onto the cleaned order table with row-count and uniqueness assertions.
5. **Triage** with three explicit business signals, then export the queue.

**Skills demonstrated:** multi-source data cleaning with pandas, ID-level joins and reconciliation, translating a business question into explainable rules, matplotlib reporting, and CSV/Excel handover design.

---

## Key findings

### 1. The refund backlog is the biggest operational exposure

**642 of 1,350 refund requests (47.6%)** are `Pending` or `Failed`, worth **₹7.37M — 48.8% of the ₹15.08M requested**. They touch **540 orders (33.8% of the book)**. Failed cases alone hold ₹2.12M.

→ Run a weekly refund-aging review and start with the 188 failed cases.

### 2. Delivery misses are common, but mostly short

**651 of 1,113 measurable deliveries (58.5%)** arrived after the promised date; **234 were more than three days late**. The median delay is 1 day, the 90th percentile is 5 days and the maximum is 10 — most misses are small, but they still generate contacts. A further 13 delivered orders have no actual date and are excluded rather than counted as on time.

<p align="center"><img src="reports/figures/02_delivery_delay_buckets.png" alt="Delivery performance against the promised date" width="700"></p>

### 3. City ranking flips when you use rates instead of counts

Jaipur has the **most** late orders (64), yet ranks **sixth by rate (60.4%)**. **Indore has the highest late-delivery rate (67.1%, 55 of 82)**, followed by Ahmedabad (63.4%) and Kolkata (63.0%). Capacity decisions should use rates with volume context, not raw counts.

<p align="center"><img src="reports/figures/03_city_late_rate.png" alt="Late-delivery rate by city against the network average" width="760"></p>

### 4. Complaints are unresolved and often repeat

**881 of 1,500 complaints (58.7%)** are still open or in progress, including **503 `Open`**. **395 orders (41.7% of the 947 orders with any complaint)** carry more than one complaint. Delivery Delay (245) and Product Quality (241) are the largest categories.

<p align="center"><img src="reports/figures/04_refund_complaint_status.png" alt="Refund and complaint backlog by status" width="820"></p>

→ Sample repeat customers — three customers have 10 complaints each — to find first-contact failures.

### 5. A small High-priority group concentrates the work

**234 orders (14.6%)** qualify as High priority. They hold **415 complaints (28.0% of the 1,480 linked complaints)**, including **142 open complaints**, and **₹3.66M of requested refunds (24.7% of order-linked refunds)**. At the other end, 288 orders (18.0%) have no refund or complaint at all.

<p align="center"><img src="reports/figures/05_priority_distribution.png" alt="Support triage queue: High, Medium and Low priority order counts" width="640"></p>

---

## Triage rules and results

| Signal | Rule |
|---|---|
| Late delivery | Delivered more than 3 days after the promised date |
| Refund attention | At least one refund is `Pending` or `Failed` |
| Repeat contact | More than one complaint on the order |

**High** = two or more signals · **Medium** = exactly one · **Low** = none. The rules are deliberately explicit, so any priority can be explained without a black-box model.

| Priority | Orders | Share | Order value | Refunds requested | Open complaints |
|---|---:|---:|---:|---:|---:|
| High | 234 | 14.6% | ₹0.75 Cr | ₹3.66 M | 142 |
| Medium | 678 | 42.4% | ₹2.13 Cr | ₹8.14 M | 248 |
| Low | 688 | 43.0% | ₹2.16 Cr | ₹3.03 M | 105 |
| **Total** | **1,600** | **100%** | **₹5.04 Cr** | **₹14.83 M** | **495** |

Order-linked totals exclude 18 refund and 20 complaint rows that reference unknown order IDs; the notebook reports those orphans separately.

---

## Repository structure

```text
flipkart-support-analytics/
├── data/
│   ├── README.md
│   ├── customer_complaints.json
│   ├── orders.csv
│   └── refunds.xlsx
├── notebooks/
│   └── flipkart_support_analytics.ipynb   # executed narrative analysis
├── reports/
│   ├── figures/                            # 5 portfolio-ready charts
│   ├── support_summary.xlsx                # 4-sheet supervisor summary
│   └── support_triage_report.csv           # 1,600-order working queue
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

---

## Quickstart

The repository includes all three (fictional) source files, so the notebook runs immediately — no downloads, API keys or external services.

```bash
git clone <your-repo-url>
cd flipkart-support-analytics

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt

jupyter lab notebooks/flipkart_support_analytics.ipynb
```

Run all cells. The notebook rewrites the charts and both handover files under `reports/`. It also opens in Google Colab if you upload the three files to the session.

**Handover outputs**

- `reports/support_triage_report.csv` — one row per order, ordered High → Medium → Low, with every signal retained for audit.
- `reports/support_summary.xlsx` — priority summary, city performance, refund outcomes and complaint types.

---

## Data dictionary

| File | Grain | Key | Fields |
|---|---|---|---|
| `data/orders.csv` | one row per order (1,600 unique) | `order_id` | `customer_id`, `customer_city`, `order_date`, `promised_delivery_date`, `actual_delivery_date`, `product_category`, `order_amount` (INR), `order_status` |
| `data/refunds.xlsx` | one row per refund request (1,350 unique) | `refund_id` | `order_id`, `refund_amount`, `refund_date`, `refund_status` |
| `data/customer_complaints.json` | one row per complaint (1,500 unique) | `complaint_id` | `order_id`, `customer_id`, `complaint_date`, `complaint_type`, `complaint_status` |

**Derived fields**

| Field | Definition |
|---|---|
| `delivery_delay_days` | Actual minus promised date, only for delivered orders with both dates |
| `is_late` | `delivery_delay_days > 0` |
| `refund_count`, `total_refund_amount`, `pending_or_failed_refund_count` | Refund rollup per order |
| `complaint_count`, `open_complaint_count` | Complaint rollup per order (`Open` only) |
| `delayed_over_3_days`, `refund_needs_attention`, `repeated_complaints` | The three triage signals |
| `signal_count`, `support_priority` | Number of signals (0–3) and the resulting High / Medium / Low label |

---

## Data-quality decisions

- **Duplicates:** 24 order, 21 refund and 25 complaint rows removed by keeping the first record per ID. There is no update timestamp, so “first” is the only defensible rule available.
- **Labels:** statuses arrived in case/whitespace variants (12, 6 and 6 raw labels). They were trimmed and title-cased to 4, 3 and 3 canonical values.
- **Multiple issues:** refunds and complaints are deduplicated by their **own IDs**, not `order_id`. Several genuine issues on one order are preserved and counted.
- **Missing dates:** 13 delivered orders have no actual delivery date. Their delay stays blank and they are excluded from the late rate — never treated as on time.
- **Orphan records:** 18 refund and 20 complaint rows reference order IDs that are not in the orders file. They are excluded from the order-level view but reported in the reconciliation table.

---

## Limitations

- **Synthetic data.** All records are fictional training data covering Jan–Aug 2026; findings illustrate the workflow, not Flipkart's real performance.
- **Rates versus counts.** City volumes are small (82–108 measurable deliveries), so city rates are directional. Confidence intervals or a minimum-volume rule would sharpen comparisons.
- **Heuristic priority.** The queue is a transparent three-signal rule with equal weights, not a prediction or a causal model. SLA value, customer history and refund value could turn it into a validated scoring model.
- **Single snapshot.** There is no time series here, so the analysis cannot show whether backlogs are improving or deteriorating.

## What I would do next

- Schedule the workflow as a script and add `pytest` coverage around the reconciliation assertions.
- Add refund-age buckets and cohort trends to separate old debt from new debt.
- Publish the priority summary to a BI dashboard and track High-queue clearance weekly.
- Replace the equal-weight rule with a validated score once outcome data (resolution time, repeat contact) is available.

---

## Author

**Madhav Singh Rathore** — data analytics capstone project.

Released under the [MIT License](LICENSE).
