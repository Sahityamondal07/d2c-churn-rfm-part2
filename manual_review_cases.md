# Manual Review Cases (Edge Case Analysis)

The segmentation model catches 90% of customers, but the following 10 customer profiles require manual human review to decide the best retention approach:

1. **CUST00001:** Bought recently, but last order had a 1-star rating. (Action: Segment says Champion due to spend, but manual review suggests sending a replacement item to fix the 1-star experience).
2. **CUST00002:** 8 web sessions and 4 cart additions in the last 30 days, but hasn't completed checkout. (Action: Trigger an immediate abandoned cart email with a 10% 24-hour expiry code).
3. **CUST00005:** Very high frequency (180d), but only buys when a `bundle_discount` intervention is applied. (Action: Do not give standard discounts; only offer bulk-buy incentives).
4. **CUST00006:** Recency is great (1 day), but they raised a `damaged_item` ticket yesterday. (Action: Pause all marketing emails immediately until the ticket is resolved to avoid tone-deaf messaging).
5. **CUST00012:** High monetary value, but sentiment score on their last call was -1.0. (Action: Flag for a personal VIP concierge call; automated emails will only anger them further).
6. **CUST00015:** Has organic acquisition and high loyalty tier, but zero web sessions in 30 days. (Action: Send a product replenishment reminder based on their last purchase lifecycle).
7. **CUST00022:** Bought once 107 days ago (Dormant), but just opened 3 emails this week. (Action: Move from Dormant to At-Risk and send a targeted win-back offer).
8. **CUST00030:** High monetary value but 100% of orders have been returned (`returned = 1`). (Action: Do not spend retention budget here; they are costing the company money in reverse logistics).
9. **CUST00045:** Has low monetary value, but 61 product views in 30 days. (Action: They are highly engaged but price-sensitive. Offer a first-time "step-up" discount).
10. **CUST00050:** Bought a high-value item, never raised a ticket, but churned. (Action: Investigate if the product lifecycle simply ended, e.g., a 6-month supply of a product, meaning they aren't actually "lost", just waiting to run out).