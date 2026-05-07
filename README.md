# Customer Segmentation in E-Commerce

## Objective
Customer segmentation analysis to support business decisions in marketing and retention, identifying different customer profiles based on their purchasing behavior.

---

## Project Structure
project/
│
├── data/
│ ├── raw/ # Original data
│ └── processed/ # Cleaned and transformed data
│
├── notebooks/
│ ├── 01_eda.ipynb
│ └── 02_rfm_segmentation.ipynb
│
├── powerbi/ # Dashboard files
├── reports/ # Visual outputs and images
│
└── README.md

## Dataset
Real e-commerce dataset (public source), including:
- Orders
- Customers
- Payments
- Order items

---

## Methodology
The project follows these main steps:

- **Exploratory Data Analysis (EDA)**  
  Data cleaning, filtering valid orders, and joining datasets.

- **RFM Analysis**  
  Calculation of:
  - Recency (time since last purchase)
  - Frequency (number of purchases)
  - Monetary (total spend)

- **Customer Segmentation**  
  Customers are classified into value segments:
  - Low
  - Medium
  - High

---

## Key Insights
- Most customers are concentrated in the **medium-value segment**
- A large portion of customers are **one-time buyers**
- The **high-value segment is small**, indicating low customer loyalty
- There is a strong opportunity to improve **retention and recurrence strategies**

---

## Business Insights
- Medium-value customers generate most of the platform revenue.
- High-value customers represent a small segment with high average spending.
- Low-value customers show low recurrence and retention potential.
- Customer concentration in medium segments suggests opportunities for loyalty strategies.

## Dashboard Preview

### General Overview

![General Overview](reports/vision_general.png)

---

### Segment Analysis

![Segment Analysis](reports/analisis_segmentos.png)

---

### RFM Segment Distribution

![RFM Segmentation](reports/rfm_segments_distribution.png)

---

## 🛠 Tools

- Python (Pandas, Matplotlib)
- SQL
- Power BI

---

## 🚀 Next Steps

- Build interactive dashboard in Power BI
- Analyze revenue by segment
- Develop targeted marketing strategies