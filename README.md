# Late Deliveries and Bad Reviews: Olist E-Commerce Analysis

An analysis of **~100,000 real e-commerce orders** from Olist, a Brazilian online marketplace, using **Python (Pandas, Matplotlib)**.

---

## The question

**Do late deliveries cause bad reviews, and where should the company fix delivery first?**

## The data

| | |
|---|---|
| Source | [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle) |
| Orders | 99,441 |
| Period | 2016 to 2018 |
| Tables used | 6: orders, reviews, customers, order items, products, category translation |

This is real company data, released by Olist with names hidden. Before starting, I checked it looked real: customers are spread unevenly (42% from São Paulo), some dates are missing for cancelled orders, and the busiest day is Black Friday (24 Nov 2017).

## Tools

- **Python, Pandas**: loading, cleaning, joining tables (`merge`), grouping (`groupby`, `agg`), grouping numbers into ranges (`pd.cut`)
- **Matplotlib**: charts

---

## Key findings

### 1. Late orders are 7 times more likely to get a bad review

![Bad reviews](chart1_bad_reviews.png)

Only **6.7%** of delivered orders were late (6,409 of 96,353). But:

| | Average review | Bad reviews (1–2 stars) |
|---|---|---|
| On time | 4.29 ★ | 9.3% |
| Late | 2.27 ★ | **62.4%** |

### 2. Every day late costs stars, most in the first week

![Stars by delay](chart2_delay_stars.png)

| Delay | Average review |
|---|---|
| On time | 4.29 ★ |
| 1–3 days late | 3.29 ★ |
| 4–7 days late | 2.10 ★ |
| 8–14 days late | 1.68 ★ |
| 15+ days late | 1.72 ★ |

Even 1–3 days late costs a full star. After about 8 days, scores stop falling, because the customer is already as unhappy as they get.

### 3. Rio de Janeiro is the best place to fix delivery first

![Late orders by state](chart3_states.png)

- **Northeast states have the highest late rates** (Alagoas 21%, Maranhão 17%), likely because they are far from most sellers. But they are small markets.
- **São Paulo has the most late orders (1,789)**, but only because it is huge. Its late rate (4.4%) is already below average.
- **Rio de Janeiro has both a high late rate (12%) and a large volume (1,464 late orders).** That makes it the biggest problem that can be fixed.
- Together, São Paulo and Rio account for about half of all late orders.

### 4. Product category doesn't matter, location does

The top 10 categories by revenue all have late rates between **4.9% and 7.4%**, close to the overall 6.7%. So delays depend on **where the customer lives**, not what they buy.

- **Health & Beauty** is the biggest category (R$ 1.23M) and has the highest late rate (7.4%), so it gains the most from better delivery.
- **Bed, Bath & Table** has the lowest average review (3.92 ★) even though its late rate is normal, so something else is upsetting those customers.

---

## Recommendations

1. **Fix delivery in Rio de Janeiro first**: high late rate and high volume.
2. **If an order will be late, get it there within 3 days.** After a week, the customer is lost.
3. **Give more realistic delivery estimates.** Reviews depend on arriving later than promised, so honest estimates turn some "late" orders into "on time" ones.
4. **Look into Bed, Bath & Table separately**: its low reviews are not caused by delivery.

---

## Data cleaning and checks

- **Removed about 3,000 orders with no delivery date** (mostly cancelled or never delivered), since lateness can't be measured without one.
- **768 orders had no review**, mostly delivered orders where the customer didn't leave one. These were left out of review analysis.
- **Left out states with fewer than 100 orders** (for example Roraima, 41 orders), because their percentages are unreliable.
- **Used a LEFT JOIN for product categories**, so sales of products with no category were not lost from revenue totals.
- **Noticed that Sep–Oct 2018 has only 20 orders**: data collection stopped then. Sales did not crash.

## Limits

- The data shows that late orders get worse reviews, but not every bad review is caused by delay.
- 547 orders have more than one review, so they count more than once in review averages. This is less than 1% of orders.
- Reasons such as "distance from sellers" are likely explanations, not proven.

---

## Files

| File | What it is |
|---|---|
| `olist_analysis.ipynb` | The full Python notebook |
| `chart1_bad_reviews.png` | Bad reviews: on time vs late |
| `chart2_delay_stars.png` | Average stars by days late |
| `chart3_states.png` | Late orders by state |

The raw data files are not included because they are large. Download them from the Kaggle link above.
