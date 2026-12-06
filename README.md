# End-to-End Supply Chain & Logistics Analytics (MySQL)


https://github.com/user-attachments/assets/34726ac4-edb4-48ff-ac0c-79bac2d73d84


## 📌 Project Overview
This project analyzes the **DataCo Smart Supply Chain Dataset (105,000+ records)** to identify operational bottlenecks, late delivery risks, fraud patterns, and top revenue-generating product categories using **MySQL**.

## 🛠️ Workflow & Methodology
1. **Data Cleaning & Standardization:** Resolved 90,000+ missing values in `Order Zipcode` and `Customer Lname`, fixed corrupted UTF-8 city names, and validated pricing/quantity integrity.
2. **Database Normalization:** Transformed a flat denormalized table into **6 relational tables** (`departments`, `categories`, `products`, `customers`, `orders`, `order_items`) linked via Primary and Foreign Keys.
3. **Business KPI Analysis:** Leveraged **Multi-table JOINs, CTEs, Window Functions (`DENSE_RANK`), and Conditional Aggregation** to extract actionable insights.

## 📊 Key Business Insights
* **Logistics Bottleneck:** First Class shipping has a 96.56% late delivery rate(7,277 out of 7,536 orders), followed by Second Class at 78.17%, while Standard Class has the lowest late delivery rate at 38.38%.
https://github.com/user-attachments/assets/7e932168-b491-4549-876a-5a2a5994d90f

* **Top Revenue Drivers:** Water Sports generated $3,113,844 in revenue and $325,146 in profit, while Cleats generated $2,634,462 in revenue and Camping & Hiking generated $2,641,623 in revenue.
https://github.com/user-attachments/assets/ce5b0a3a-1667-4fef-873d-40253da87b5b


* **Fraud Risk:** Western Europe(139 fraud orders) and Central America (114 fraud) High concentrations of `SUSPECTED_FRAUD` orders occur in specific regions using `TRANSFER` payment modes.

https://github.com/user-attachments/assets/31d86a09-f52d-44bc-9ba6-79d272f40436

## 💡 Recommendations
* Audit and renegotiate SLAs with First Class and Second Class logistics partners.
* Implement automated verification rules for high-value `TRANSFER` transactions in high-risk regions.
* Maintain higher safety stock levels for top-performing categories Water Sports, Cleats aur Camping & Hiking.
