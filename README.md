# 🛒 Olist E-Commerce Sales & Delivery Analytics

An end-to-end data analytics project on the **Olist Brazilian e-commerce dataset**. Data is cleaned and analysed in **Python (pandas)**, then visualised in an interactive two-page **Power BI** dashboard covering sales performance, delivery operations and customer satisfaction.

---

## 🎯 Business Questions

| # | Question | Area |
|---|----------|------|
| 1 | How have monthly revenue and orders trended over time? | Sales growth |
| 2 | Which 10 product categories generate the most revenue? | Product performance |
| 3 | Which states bring in the most revenue? | Geography |
| 4 | How long does delivery take, and what % of orders arrive late? | Operations |
| 5 | Do late deliveries get lower review scores? | Customer satisfaction |

---

## 📊 Dashboard Preview

### Page 1 – Sales Performance Overview
[Sales Overview](https://github.com/vishalbaliyan4/python-powerbi-ecommerce-analystics/blob/main/sales_overview.png)

### Page 2 – Delivery Performance & Customer Reviews
[Delivery and Reviews](https://github.com/vishalbaliyan4/python-powerbi-ecommerce-analystics/blob/main/delivery_reviews.png)

---

## 🔑 Key Findings

- **Total revenue:** ~13.18M BRL across **~96K delivered orders** (Jan 2017 – Aug 2018), with an **average order value of ~137 BRL**.
- **Top categories:** `health_beauty`, `watches_gifts`, `bed_bath_table`, `sports_leisure`, `computers_accessories`.
- **Top states:** **São Paulo (SP)** alone generates ~5.05M BRL, far ahead of RJ (~1.75M) and MG (~1.55M).
- **Delivery:** average delivery time is **~12 days**, and **~6.8%** of orders arrive late.
- **Late deliveries hurt satisfaction:** average review score drops from **~4.29 (on time)** to **~2.27 (late)**.
- **Worst states for late delivery** (min. 100 orders): **AL (~21%)**, **MA (~18%)**, **SE (~15%)**.

> Note: the dashboard's month axis groups by calendar month name across both years, so the September–October dip reflects that the data ends in August 2018.

---

## 🧰 Tools & Technologies

- **Python:** pandas, matplotlib, seaborn (Google Colab / Jupyter)
- **Power BI Desktop:** DAX measures, slicers, combo charts
- **Dataset:** [Olist Brazilian E-Commerce (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

---

## 🔄 Workflow

1. **Load** the 8 Olist tables into pandas.
2. **Data quality checks:** shape, duplicates and missing values for every table.
3. **Clean:** keep only delivered orders with a delivery date, translate category names to English, keep one review per order.
4. **Merge** orders, items, products, customers and reviews into one analysis table.
5. **Feature engineering:** `revenue`, `month`, `delivery_days`, `is_late`.
6. **Analyse** the 5 business questions + extra analysis on payment methods and late deliveries by state.
7. **Export** two clean tables (`sales.csv`, `orders.csv`) for Power BI.
8. **Build** the Power BI dashboard (2 pages with month and state slicers).

---

## 📁 Repository Structure

```
├── Olist_Ecommerce_Data_Analytics.ipynb   # Python analysis notebook
├── images/
│   ├── sales_overview.png                 # Dashboard page 1
│   └── delivery_reviews.png               # Dashboard page 2
├── data/                                  # Place Kaggle CSV files here
└── README.md
```

---

## ▶️ How to Run

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and put the CSV files in `data/`.
2. Open `Olist_Ecommerce_Data_Analytics.ipynb` in Google Colab or Jupyter.
3. Update the `path` variable in the first code cell to point to your data folder (the Drive-mount lines are only needed in Colab).
4. Run all cells. The last cell exports `sales.csv` and `orders.csv`.
5. Load those two files into Power BI Desktop to recreate the dashboard.

```bash
pip install pandas matplotlib seaborn jupyter
```

---

## 💡 Recommendations

- Investigate logistics and carrier partners in high-delay states (AL, MA, SE) to cut late deliveries.
- Set more realistic delivery estimates where late rates are high, since lateness strongly lowers review scores.
- Focus marketing and inventory on top categories, and grow the customer base outside São Paulo.

---

## 👤 Author

**Vishal Baliyan**
🔗 [LinkedIn](https://www.linkedin.com/) · 💻 [GitHub](https://github.com/)

⭐ If you found this project useful, consider giving it a star!
