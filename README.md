# E-Commerce Delivery Performance & Customer Satisfaction Analysis

## 1. Business Question

> **What are the key factors driving late deliveries in e-commerce, and how does delivery performance impact customer satisfaction and seller ratings?**

---

## 2. Dataset Overview

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

| File | Description |
|------|-------------|
| `olist_orders_dataset.csv` | Order status & timestamps |
| `olist_order_items_dataset.csv` | Items per order, price, freight |
| `olist_products_dataset.csv` | Product details & category |
| `olist_order_reviews_dataset.csv` | Customer review scores |
| `olist_customers_dataset.csv` | Customer city & state |
| `olist_sellers_dataset.csv` | Seller location |
| `olist_order_payments_dataset.csv` | Payment method & value |
| `olist_geolocation_dataset.csv` | Geolocation coordinates |
| `product_category_name_translation.csv` | Category name (EN) |

- **Period:** September 2016 – September 2018
- **Total Orders Analyzed:** 113,314
- **States Covered:** 27 (all Brazilian states)
- **Product Categories:** 71

---

## 3. Methodology

### Tools & Technologies
- **Python (Pandas)** — Data cleaning & feature engineering
- **Matplotlib / Seaborn** — Exploratory Data Analysis (EDA)
- **Power BI + DAX** — Interactive dashboard (4 pages)
- **Kaggle Notebook** — Cloud environment

### Data Processing Steps
1. Load all 9 CSV files and join via `order_id`, `customer_id`, `seller_id`, `product_id`
2. Parse datetime columns (`order_purchase_timestamp`, `order_delivered_customer_date`, `order_estimated_delivery_date`)
3. Engineer key column:
   ```
   delivery_delay_days = actual_delivery_date - estimated_delivery_date
   ```
4. Categorize delay:
   - **On-time:** delay ≤ 0 days
   - **Late 1–7 days:** delay 1–7 days
   - **Late 7+ days:** delay > 7 days
5. Join with reviews, sellers, customers for multi-dimensional analysis

---

## 4. Key Findings

### 📦 Delivery Overview
| Metric | Value |
|--------|-------|
| Total Orders | 113,314 |
| On-Time Delivery Rate | **91.38%** |
| Late 1–7 Days | 3.64% |
| Late 7+ Days | 2.79% |
| Avg Delay Days (late orders only) | **10.49 days** |
| Avg Review Score | **4.03 / 5.00** |

- On-time rate dropped to **~80%** in March–April 2018, the worst period in the dataset
- A spike to 100% on-time was recorded in late 2016, likely due to low order volume at launch

### 🔍 Delay Deep Dive
**Top 5 Product Categories with Most Late Orders:**
1. `bed_bath_table` — ~800 late orders
2. `health_beauty` — ~700 late orders
3. `furniture_decor` — ~575 late orders
4. `sports_leisure` — ~500 late orders
5. `computers_accessories` — ~475 late orders

**Late Orders by State (Volume):**
- SP (São Paulo) and RJ (Rio de Janeiro) dominate in absolute volume — expected given population size

**Weekday vs Weekend:**
- Weekday orders have significantly higher late order volume (~3,200 Late 1–7 days) vs weekend (~900)
- Indicates operational bottleneck occurs during peak weekday processing

### ⭐ Customer Impact
| Delay Category | Avg Review Score |
|----------------|-----------------|
| On-time | **4.2** |
| Late 1–7 days | 2.9 |
| Late 7+ days | **1.8** |

- Clear inverse relationship: every additional delay category drops review score by ~1.1 points
- Review score trend declined from **4.4 (early 2017)** to below **3.5 (mid-2018)**, coinciding with order volume growth
- Scatter plot confirms: orders with delay > 10 days consistently receive review scores below 2.0

### 🗺️ Geographic Analysis
**Late Rate % by State (not volume — proportional):**
| State | Late Rate | Avg Delay Days |
|-------|-----------|----------------|
| AL (Alagoas) | **20.88%** | 9.77 days |
| MA (Maranhão) | 17.89% | 9.87 days |
| SE (Sergipe) | ~16% | ~11 days |
| CE (Ceará) | 13.63% | 14.65 days |
| PI (Piauí) | ~14% | ~13 days |
| SP (São Paulo) | **~5%** | 8.43 days |

- **Key insight:** SP has the *lowest* late rate despite highest order volume — strong logistics infrastructure
- **AP (Amapá)** has the highest avg delay days at **96.33 days** — likely data anomaly or extreme remoteness
- Northeast Brazil (AL, MA, SE, CE, PI) consistently underperforms across all delay metrics

---

## 5. Business Recommendations

### 🔴 Recommendation 1 — Prioritize Logistics Infrastructure in Northeast Brazil
**Finding:** AL (20.88%), MA (17.89%), SE, CE, and PI have the highest late rates proportionally, well above the national average of 6.58% — not due to high order volume, but due to weak logistics infrastructure.

**Recommendation:** Add local logistics partners or distribution warehouses in the Northeast region (at minimum in Fortaleza/CE and Maceió/AL) to reduce delivery estimates by 3–5 days. Target: bring Northeast late rate down from ~15% to below 10%.

---

### 🔴 Recommendation 2 — Audit High-Delay Product Categories
**Finding:** `bed_bath_table` and `health_beauty` consistently have the highest late orders (~800 and ~700 respectively). These categories likely involve large or heavy products requiring special handling.

**Recommendation:** Enforce stricter delivery SLAs (Service Level Agreements) for sellers in these categories. Consider automatic penalties if a seller's late rate exceeds 15% within a 30-day period. Audit packing and courier handover processes for high-volume categories.

---

### 🟠 Recommendation 3 — Improve Weekday Operational Capacity
**Finding:** Late order volume on weekdays (~3,200 orders) is nearly 3.5x higher than on weekends (~900 orders). This is not purely a volume issue — there is an operational bottleneck in daily fulfillment processes.

**Recommendation:** Conduct a SOP audit for picking & packing on Monday–Wednesday (peak volume days). Increase logistics staffing at the start of the week and optimize courier pickup schedules from seller warehouses to avoid end-of-day backlogs.

---

### 🟠 Recommendation 4 — Proactive Intervention to Prevent Negative Reviews
**Finding:** Orders delayed 1–7 days receive an average review score of 2.9 (down from 4.2 for on-time). Delays beyond 7 days drop scores to 1.8. Every delay tier has a significant and direct impact on platform ratings.

**Recommendation:** Implement a proactive notification system — alert customers as soon as an order is detected to be running late (not after the fact). Offer automatic compensation vouchers for orders delayed more than 3 days. This approach has proven effective in maintaining review scores on other e-commerce platforms.

---

### 🟡 Recommendation 5 — Identify and Develop Underperforming Sellers
**Finding:** Several sellers have a late rate above 10% with hundreds of orders — for example, one seller with 1,156 total orders has 121 late orders (10.54%) and an avg review of 4.12, suggesting room for improvement. Sellers with review scores below 3.5 and high late rates are the top intervention priority.

**Recommendation:** Launch a monthly **Seller Performance Scorecard** program. Sellers with a late rate above 10% must complete delivery SOP training. Sellers who consistently underperform (3+ consecutive months) should have their platform visibility reduced or receive a formal warning.

---

## 6. Dashboard Preview

### Page 1 — Delivery Overview
![Delivery Overview](Screenshots/page1_delivery_overview.png)

### Page 2 — Delay Deep Dive
![Delay Deep Dive](Screenshots/page2_delay_deep_dive.png)

### Page 3 — Customer Impact Analysis
![Customer Impact](Screenshots/page3_customer_impact.png)

### Page 4 — Geographic Analysis
![Geographic Analysis](Screenshots/page4_geographic_analysis.png)

---

## 7. Tools & Technologies

| Tool | Usage |
|------|-------|
| Python 3.12 | Data processing |
| Pandas | Data manipulation & feature engineering |
| Matplotlib / Seaborn | EDA visualizations |
| Power BI Desktop | Interactive dashboard |
| DAX | Custom measures & KPIs |
| Kaggle Notebook | Cloud development environment |
| GitHub | Version control & project hosting |

---

## 8. How to Run

### Python Analysis
```bash
# Clone repository
git clone https://github.com/username/ecommerce-delivery-analysis.git
cd ecommerce-delivery-analysis

# Install dependencies
pip install pandas matplotlib seaborn jupyter

# Download dataset from Kaggle
# Place all 9 CSV files in data/raw/

# Run notebooks in order
jupyter notebook notebooks/01_data_cleaning.ipynb
jupyter notebook notebooks/02_eda.ipynb
jupyter notebook notebooks/03_impact_analysis.ipynb
```

### Power BI Dashboard
1. Open `dashboard/ecommerce_delivery_dashboard.pbix`
2. If prompted, update data source path to your local `outputs/master_dataset.csv`
3. Click **Refresh** to reload data

### Project Structure
```
ecommerce-delivery-analysis/
├── data/
│   └── raw/                  # 9 original CSV files from Kaggle
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   └── 03_impact_analysis.ipynb
├── outputs/
│   └── master_dataset.csv    # Cleaned & merged dataset
├── dashboard/
│   └── ecommerce_delivery_dashboard.pbix
├── screenshots/
│   ├── page1_delivery_overview.png
│   ├── page2_delay_deep_dive.png
│   ├── page3_customer_impact.png
│   └── page4_geographic_analysis.png
└── README.md
```

---

*Dataset: Olist Brazilian E-Commerce Public Dataset | Period: 2016–2018 | Orders: 113,314*

