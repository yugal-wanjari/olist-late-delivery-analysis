# Late Deliveries and Bad Reviews: Olist E-Commerce Analysis

An analysis of **about 100,000 real e-commerce orders** from Olist, a Brazilian online marketplace, using **Python (Pandas, Matplotlib)**.

---

## Summary

- **Problem:** 1 in 8 customers left a 1–2 star review, and only 3% ever ordered again.
- **Main cause:** late delivery. 62% of late orders got a bad review, vs 9% of on-time orders.
- **Impact:** BRL 1.15 million (7.5% of revenue) arrived late, and customers whose first order was late were less likely to come back.
- **Recommendation:** fix delivery in Rio de Janeiro first.

---

## The question

**Do late deliveries cause bad reviews, how much revenue is affected, and where should the company fix delivery first?**

## The data

| | |
|---|---|
| Source | [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle) |
| Orders | 99,441 (96,470 delivered) |
| Period | 2016 to 2018 |
| Tables used | 7: orders, reviews, customers, payments, order items, products, category translation |

This is real company data, released by Olist with names hidden. Before starting, I checked that it looked real: customers are spread unevenly (42% from São Paulo), delivery dates are missing mainly for cancelled orders, and the busiest day is Black Friday (24 Nov 2017). Sep–Oct 2018 have only 20 orders because data collection stopped there, so I don't use monthly sales trends.

## Cleaning

- **Duplicate reviews:** 547 orders had more than one review. I kept the latest one, so each order counts once.
- **Delivered orders only:** orders with no delivery date (mostly cancelled) can't be late or on time, so they were removed.
- **Split payments:** an order can be paid in parts (for example card + voucher), so payments were added up per order before calculating revenue.
- **Categories:** products with no category are labelled "unknown", and untranslated categories keep their Portuguese name, so no sales are dropped.
- **Checks:** I used `assert` to confirm each order appears only once after joining tables.

## Tools

- **Python, Pandas:** loading, cleaning, joining tables (`merge`), grouping (`groupby`, `agg`), grouping numbers into ranges (`pd.cut`)
- **Matplotlib:** charts

---

## How I chose the problem

I first looked at the whole business before picking anything to investigate.

| What I checked | Result |
|---|---|
| Growth | Orders grew about 9× in a year (800 in Jan 2017 → 7,269 in Jan 2018) |
| Delivery | Only 6.8% of orders were late; the typical order arrived 12 days **before** the promised date |
| Satisfaction | 12.8% of reviewed orders got 1–2 stars (about 1 in 8) |
| Repeat customers | Only 3.1% of customers ever ordered again |

Growth and delivery speed look healthy. Bad reviews and very few repeat customers are the problems, so I looked for what causes bad reviews.

## Key findings

### 1. Late delivery is the biggest cause of bad reviews

I compared six possible causes. Late delivery has by far the biggest effect.

| Possible cause | Bad reviews without it | Bad reviews with it | Difference | Share of orders |
|---|---|---|---|---|
| **Late delivery** | 9.3% | **62.4%** | **+53.2 pts** | 6.7% |
| Items from 2+ sellers | 12.3% | 47.2% | +34.8 pts | 1.3% |
| Slow delivery (slowest 25%) | 8.5% | 26.3% | +17.8 pts | 23.9% |
| 2+ items | 11.3% | 26.7% | +15.5 pts | 9.9% |
| Expensive (top 25%) | 11.9% | 15.5% | +3.6 pts | 24.7% |
| High shipping cost (top 25%) | 12.6% | 13.5% | +0.9 pts | 25.0% |

Payment type barely matters (11–14% bad reviews for every type). Late orders are only 7% of orders but **a third (32.5%) of all bad reviews**.

![Bad reviews](chart1_bad_reviews.png)

### 2. Every day late costs stars, most in the first week

![Stars by delay](chart2_delay_stars.png)

| Delay | Average review | Orders |
|---|---|---|
| On time | 4.29 | 89,443 |
| 1–3 days late | 3.29 | 1,852 |
| 4–7 days late | 2.10 | 1,748 |
| 8–14 days late | 1.67 | 1,446 |
| 15+ days late | 1.72 | 1,335 |

Even 1–3 days late costs about a full star. After about 8 days, scores stop falling, because the customer is already as unhappy as they get.

### 3. About BRL 1.15 million of revenue arrived late

| | Revenue |
|---|---|
| All delivered orders | BRL 15.42 million |
| Orders that arrived late | **BRL 1.15 million (7.5%)** |
| Late orders that also got a 1–2 star review | **BRL 721,000** |

These customers paid and received their orders, so this money wasn't lost. It shows how much revenue came with a bad experience.

**Did it cost future sales?** Among customers whose first order was before March 2018 (so they had time to come back), those whose first order arrived late were about a quarter less likely to buy again: **3.2% vs 4.1%**. Repeat buying is rare overall, so this is a sign rather than proof.

### 4. Rio de Janeiro is the best place to fix delivery first

![Late orders by state](chart3_states.png)

I only compared states with at least 100 orders, because small states give unreliable percentages.

- **Northeast states have the highest late rates** (Alagoas 21%, Maranhão 17%), likely because they are far from most sellers. But they are small markets.
- **São Paulo has the most late orders (1,820)**, but only because it is huge. Its late rate (4.5%) is already below average.
- **Rio de Janeiro has both a high late rate (12.1%) and a large volume (1,495 late orders).** That makes it the biggest problem that can be fixed.

### 5. Product category doesn't matter, location does

The top 10 categories by revenue all have late rates between **5.4% and 7.5%**, close to the overall 6.8%. So delays depend on **where the customer lives**, not what they buy.

- **Bed, Bath & Table** has the lowest average review of the top 10 (4.00) even though its late rate is normal, so something else is upsetting those customers.

---

## Recommendations

1. **Fix delivery in Rio de Janeiro first.** It has both a high late rate (12%) and the second-highest number of late orders (1,495).
2. **If an order will be late, get it there within 3 days.** Reviews drop fastest in the first week; after about 8 days the customer is already lost.
3. **Fix logistics, not the estimates.** Orders already arrive about 12 days earlier than promised, so late orders are real delivery failures, not tight promises.
4. **Look into Bed, Bath & Table separately.** Its low reviews are not explained by delivery; reading its 1–2 star comments is the next step.
5. **Look into orders from 2+ sellers.** They get many bad reviews (47%), probably because they arrive in separate packages, though they are only about 1% of orders.

## Limits

- This shows a strong link between late delivery and bad reviews, not proof that every bad review is caused by delay.
- About 650 delivered orders have no review; they are included in late-rate and revenue numbers but not in review numbers.
- "Distance from sellers" is a likely explanation for Northeast delays, not tested here.

## Next steps

- Calculate seller-to-customer distance to test the distance explanation.
- Read a sample of 1–2 star review comments to see what share mention delay.

---

## Files

| File | What it is |
|---|---|
| `olist_analysis.ipynb` | The full analysis, step by step |
| `chart1_bad_reviews.png` | Bad reviews: on-time vs late |
| `chart2_delay_stars.png` | Average review by days late |
| `chart3_states.png` | Late orders by state |

The data files are not included because of their size. Download them from the Kaggle link above and put them in the same folder as the notebook to run it.
