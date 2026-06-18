# D2C Churn Project - Part 2: RFM & Retention Strategy

This repository contains Part 2 of the D2C Customer Churn capstone. It focuses on building RFM (Recency, Frequency, Monetary) segments mixed with behavioural signals to drive targeted retention actions.

## Files in this Repository
* `rfm_segmentation.ipynb`: Notebook containing data leakage checks, RFM feature engineering, and segment assignment.
* `segments.csv`: The output file mapping every `customer_id` to their designated segment alongside their RFM metrics.
* `retention_strategy.md`: Business memo defining the segments, recommended actions, and campaign budget priorities.
* `manual_review_cases.md`: Deep dive into 10 edge-case customers requiring human intervention.

## How to Run
1. Clone the repository.
2. Ensure the raw dataset files (`customers.csv`, `orders.csv`, `support_tickets.csv`, `web_events_snapshot.csv`) are in the same directory.
3. Install dependencies: `pip install -r requirements.txt`
4. Run `rfm_segmentation.ipynb` to generate the `segments.csv` output.