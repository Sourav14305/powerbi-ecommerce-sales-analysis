# 📊 Madhav E-Commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyses e-commerce sales, profit and customer behaviour across Indian states, product categories and payment modes.

![Dashboard Preview](dashboard.png)

---

## 🎯 Objective

To turn raw order data into clear, actionable business insights by answering questions such as:

- Which states, cities and customers drive the most revenue and profit?
- Which product categories and sub-categories are profitable, and which lose money?
- How do customers prefer to pay, and which payment modes are most profitable?

---

## 🗂️ Dataset

Two related tables joined on **Order ID**:

| File | Rows | Columns |
|------|------|---------|
| `Orders.csv` | 500 | Order ID, Order Date, CustomerName, State, City |
| `Details.csv` | 1,500 | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |

- **Period:** January – December 2018
- **Relationship:** One-to-many (Orders → Details) on `Order ID`

---

## 🛠️ Tools & Skills

- **Power BI Desktop**: data modelling, visuals, slicers
- **DAX**: calculated measures (Total Amount, Total Profit, Total Quantity, AOV)
- **Data modelling**: relationships between the Orders and Details tables
- **Data storytelling**: dashboard layout and insight generation

---

## 📈 Dashboard Features

- **KPI cards:** Total Amount, Quantity, Profit and Average Order Value
- **Quarter and State slicers** for interactive filtering
- **Sum of Amount by State** (bar chart)
- **Sum of Amount by Customer Name** (bar chart)
- **Quantity by Category and Sub-Category** (donut chart)
- **Quantity by Payment Mode and Sub-Category** (donut chart)
- **Profit by Month** (column chart)
- **Profit by Sub-Category** (bar chart)

---

## 🔑 Key Metrics

| Metric | Value |
|--------|-------|
| Total Sales Amount | ₹437,771 (~438K) |
| Total Profit | ₹36,963 (~37K) |
| Total Quantity Sold | 5,615 (~6K) |
| Total Orders | 500 |
| Average Order Value | ≈ ₹875 |
| Overall Profit Margin | ≈ 8.4% |

---

## 💡 Key Insights

### 🌍 Geography
- **Maharashtra (₹102K) and Madhya Pradesh (₹87K) contribute ~43% of total revenue.** Uttar Pradesh and Delhi follow well behind.
- **Madhya Pradesh earns more profit than Maharashtra** (₹7.4K vs ₹7.0K) despite lower sales, thanks to a better margin (8.4% vs 6.8%).
- **Mumbai is a margin problem:** ₹58.9K in sales but only ₹803 profit (**1.4% margin**). Pune, in the same state, earns ₹6.2K on ₹43.6K (14.1%).
- **Rajasthan and Andhra Pradesh are loss-making overall.**
- **Kerala has the highest margin (17.6%)** but on small volume.

### 🛍️ Products
- **Top profit sub-categories:** Printers (₹8.6K), Bookcases (₹6.5K), Saree (₹4.1K), Accessories (₹3.4K) and Tables (₹3.1K).
- **Saree is the top seller by quantity (795 units)**, but its margin is only 6.9%.
- **Clothing drives volume:** 3,516 units (~63% of all quantity), with Saree, Handkerchief and Stole leading.
- **Loss-making sub-categories:** Furnishings (-₹806), Electronic Games (-₹644), Kurti, Skirt and Leggings. Electronic Games brings in ₹39K in sales but still loses money.
- **Tables are a hidden gem:** only 61 units sold but a 13.9% margin.

### 👥 Customers
- **Harivansh is the top customer by amount (₹9.9K) but is loss-making (-₹157).** Vishakha is also at a loss despite high spending.
- **Madan Mohan (27.9% margin) and Madhav (19.7%)** are the most profitable among the top customers.

### 💳 Payment Modes
- **Cash on Delivery is the most used mode**, followed by UPI.
- **Credit Card is the most profitable per rupee (14.5% margin)**, while **UPI is the lowest (4.8%)**, which likely points to heavier discounts on UPI orders.

### ⚠️ Profitability Risk
- **529 of 1,500 line items (35%) were sold at a loss**, totalling about **-₹38K**, roughly equal to the entire net profit. The issue is loss-making items, not lack of sales.

---

## ✅ Recommendations

1. **Review pricing and discounts** on Furnishings, Electronic Games and loss-making clothing sub-categories (Kurti, Skirt, Leggings).
2. **Investigate Mumbai's margins** (costs, discounts, logistics) and use Pune as a benchmark.
3. **Reassess terms for high-value but loss-making customers** such as Harivansh and Vishakha.
4. **Promote high-margin products:** Printers, Bookcases, Tables and Accessories.
5. **Encourage card payments over UPI** where discounting is eroding margins.
6. **Review operations in Rajasthan and Andhra Pradesh**, which lose money overall.

---

## 📁 Repository Structure

```
├── README.md
├── dashboard.png                  # Dashboard screenshot
├── Madhav_Ecommerce_Dashboard.pbix # Power BI file
└── data/
    ├── Orders.csv
    └── Details.csv
```

---

## 🚀 How to Use

1. Clone this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If prompted, update the data source path to the `data/` folder.
4. Use the Quarter and State slicers to explore the data.

> **Note:** `Order Date` is in `dd-mm-yyyy` format. Make sure the column's locale in Power BI is set to English (India) or English (UK) so months are read correctly.

---

## 👤 Author

**Saurav**
Feel free to connect and share feedback!
