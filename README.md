# 📊 Customer & Marketing Insights Analysis

![SQL](https://img.shields.io/badge/SQL-272D78?style=flat-square)
![BigQuery](https://img.shields.io/badge/BigQuery-272D78?style=flat-square&logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-3386C7?style=flat-square&logo=python&logoColor=white)
![GA](https://img.shields.io/badge/Google_Analytics_Data-2EC4B6?style=flat-square&logo=googleanalytics&logoColor=white)

**467,260 sessions and $1.03M in revenue. Direct traffic brought in 70% of revenue from 41% of sessions, display ads earned $37.51 per session, and 86% of sessions never reached a product page.**

An end-to-end marketing analytics case study on the Google Analytics e-commerce sample dataset, covering channel performance, the purchase funnel, product revenue and customer engagement.

---

## 📌 Business Questions

1. Which marketing channels drive revenue, not just traffic?
2. Where do users drop out of the purchase funnel?
3. How concentrated is product revenue?
4. How do engaged and returning users behave compared with one-time visitors?

---

## 📁 Data

| Item | Detail |
|:--|:--|
| Source | Google Analytics Sample E-commerce Dataset (`bigquery-public-data.google_analytics_sample.ga_sessions_2017*`) |
| Period | 1 January to 1 August 2017 |
| Sessions | 467,260 |
| Transactions | 6,646 |
| Revenue | $1,028,927 |

Raw session data was aggregated in **BigQuery SQL** into four analysis tables:

| File | Description |
|:--|:--|
| `marketing_performance.csv` | Daily users, sessions, transactions and revenue by source, medium and campaign |
| `customer_behavior.csv` | One row per user: sessions, transactions, revenue, pageviews and time on site |
| `product_performance.csv` | Units sold and revenue for 388 products |
| `funnel_metrics.csv` | Sessions, product views and purchases |

---

## 🧠 Approach

1. **SQL (BigQuery):** flattened the nested GA session data and aggregated it into the four tables above.
2. **Data validation (Python):** checked shapes, data types and missing values, and kept zero-revenue rows because they reflect real non-buying behaviour.
3. **Channel analysis:** compared sessions, conversion rate, revenue and revenue per session by medium and source.
4. **Funnel analysis:** measured drop-off from session to product view to purchase.
5. **Product and customer analysis:** measured revenue concentration and compared engaged, high-value and low-engagement users.

---

## 📊 Key Findings

### Channel performance

| Medium | Share of sessions | Share of revenue | Conversion rate | Revenue per session |
|:--|--:|--:|--:|--:|
| Direct | 40.5% | **69.7%** | 2.48% | $3.78 |
| Organic search | 37.1% | 14.2% | 0.86% | $0.85 |
| Display (CPM) | 0.7% | **11.8%** | 2.79% | **$37.51** |
| Referral | 17.6% | 2.3% | 0.22% | $0.28 |
| Paid search (CPC) | 2.0% | 2.0% | 1.90% | $2.24 |
| Affiliate | 2.1% | 0.1% | 0.06% | $0.06 |

- **Display ads are the most efficient channel:** under 1% of sessions but nearly 12% of revenue.
- **Referral and affiliate traffic barely convert:** together they bring almost 20% of sessions but under 3% of revenue. The "Data Share Promo" affiliate campaign drove 9,761 sessions and only 6 transactions.
- **Some referral sources convert very well** despite low volume, for example mail.google.com (4.9%) and l.facebook.com (4.7%).

### Purchase funnel

| Stage | Count | Conversion from previous stage |
|:--|--:|--:|
| Sessions | 458,892 | |
| Product views | 65,310 | 14.2% |
| Purchases | 6,350 | 9.7% |

**86% of sessions never view a product**, so the biggest leak is at the top of the funnel (landing pages and navigation), not checkout.

### Products and customers

| Metric | Result |
|:--|--:|
| Products sold | 388 |
| Products that generate 60% of revenue | 63 (16% of the range) |
| Top 10 products' share of revenue | 20.5% |
| Users who purchased | 1.5% of 174,300 |
| Conversion rate, users with 2+ sessions vs 1 session | **7.2% vs 0.6%** |
| High-value users (over $500 spent) | 159 users, **65%** of customer revenue |

---

## 💡 Recommendations

1. **Scale display and test it further.** It earns ten times the revenue per session of direct traffic.
2. **Review referral and affiliate partnerships.** Cut or renegotiate low-converting sources, and keep the high-converting referrers.
3. **Fix the top of the funnel.** Improve landing pages, navigation and product discovery, since 86% of sessions never reach a product.
4. **Bring visitors back.** Users who return convert 12 times more often, so remarketing and email capture should be a priority.
5. **Protect the top products and top customers.** A small range of products and 159 customers drive most of the revenue.

---

## 🖼️ Visual Insights

### Marketing Channel Performance
![Marketing Channels](Images/marketing_channels.png)

### Funnel Drop-Off
![Funnel Drop-Off](Images/funnel_dropoff.png)

### Top Products by Revenue
![Top Products](Images/top_products.png)

---

## 📂 Repository Contents

| File | Description |
|:--|:--|
| `session_customer_eda.ipynb` | Full Python analysis with charts and commentary |
| `marketing_performance.csv`, `customer_behavior.csv`, `product_performance.csv`, `funnel_metrics.csv` | SQL outputs used in the analysis |
| `Customer & Marketing Insights Analysis.pdf` | Project report |
| `Images/` | Key charts |

---

## ⚠️ Limitations

- The customer table and the channel table were aggregated differently, so their revenue totals are not directly comparable.
- The funnel table has only three stages, so add-to-cart and checkout steps cannot be separated.
- The data is from the Google Merchandise Store, so results may not generalise to other businesses.

---

## 🛠️ Tools

- **SQL (Google BigQuery)** for extraction and aggregation
- **Python (Pandas, Matplotlib, Seaborn)** for analysis and visualisation
- **Jupyter Notebook**

---

<sub>Part of Patience Anono's analytics portfolio. See more at [padataanalytics.com](https://www.padataanalytics.com) and [github.com/PatienceAnono](https://github.com/PatienceAnono).</sub>
