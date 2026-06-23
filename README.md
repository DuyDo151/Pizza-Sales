# Pizza Sales Analysis — Power BI Dashboard

## Project Overview
An end-to-end Power BI project analyzing pizza sales data for a restaurant chain in 2015. The project covers data transformation, star schema modeling, DAX measures, and an interactive multi-page dashboard providing insights into sales performance, product trends, ingredient popularity, and order behavior.

**Tools:** Power BI Desktop, Power Query, DAX  
**Dataset:** Pizza Sales Dataset (2015)  
**Records:** 48,620 transactions · 4 categories · 32 pizza types · 5 sizes

---

## Dashboard Preview

> *Screenshot — Pizza Sales Overview*

<img width="1961" height="1152" alt="Screenshot 2026-06-23 112614" src="https://github.com/user-attachments/assets/b4da853c-080f-4b40-8a79-40e982b2f74d" />


> *Screenshot — Product Performance*

<img width="1972" height="1171" alt="Screenshot 2026-06-23 112622" src="https://github.com/user-attachments/assets/a24d52cf-d9f5-4731-bc7a-3ca14826f463" />


> *Screenshot — Ingredient & Order Analysis*

<img width="1944" height="1158" alt="Screenshot 2026-06-23 112630" src="https://github.com/user-attachments/assets/7be0dca7-779a-42e0-b424-404d46e16327" />


---

## Business Questions
1. What are the overall sales KPIs and how do they trend over time?
2. Which pizza categories and sizes drive the most revenue and quantity?
3. Who are the top and bottom performing pizzas?
4. Which ingredients are most popular across categories?
5. What is the split between single-item and multi-item orders?

---

## Key Findings

### Sales Performance
- Total Revenue: **$817.86K** from **21,350 orders**
- Average Order Value: **$38.31**
- Average Pizzas per Order: **2.32**
- **July** is peak revenue month; **October** is the lowest
- **Friday** has the highest order volume; **Sunday** the lowest
- Peak hours are **12:00–13:00** (lunch) and **17:00–19:00** (dinner)

### Product Insights
- **Classic** category leads in revenue (~26.9%) and order volume
- **The Thai Chicken Pizza** is the top seller by revenue
- **The Brie Carre Pizza** consistently ranks last in both revenue and quantity
- **Size L** dominates across all categories — customers prefer large pizzas
- **XL and XXL** sizes have very limited demand

### Ingredient Insights
- **Garlic** (27,913) and **Tomatoes** (27,052) are the most used ingredients across all categories
- Ingredient popularity varies significantly by category — Chicken pizzas favor Chipotle Sauce and Jalapeno Peppers

### Order Behavior
- **61.59% of orders are multi-item** (multiple pizza types per order)
- **Average time between consecutive orders: 24.58 minutes**

---

## Data Model

Star schema with 3 dimension tables and 1 fact table:

```
DimDate (365 rows)          DimPizza (91 rows)
     |                           |
     | 1:many                    | 1:many
     |                           |
          Fact_Orders (48,620 rows)
               |
               | 1:many
               |
     Bridge_DimIngredient ── DimIngredient (65 unique ingredients)
```

**Tables:**
- `Fact_Orders` — order_id, date, time, pizza_id, quantity, hour
- `DimPizza` — pizza_id, name, category, size, price, ingredients
- `DimDate` — Date, Year, MonthName, MonthNumber, WeekDayName, WeekDayNumber, WeekNumber, Quarter
- `Bridge_DimIngredient` — pizza_id, category, ingredient
- `DimIngredient` — ingredient_id, ingredient

---

## DAX Measures

```dax
Total Revenue = 
SUMX(Fact_Orders, Fact_Orders[quantity] * RELATED(DimPizza[price]))

Total Orders = DISTINCTCOUNT(Fact_Orders[order_id])

Total Quantity Sold = SUM(Fact_Orders[quantity])

Average Order Value = DIVIDE([Total Revenue], [Total Orders])

Avg Pizzas per Order = DIVIDE([Total Quantity Sold], [Total Orders])

Ingredient Quantity = 
CALCULATE(
    [Total Quantity Sold],
    TREATAS(VALUES(Bridge_DimIngredient[pizza_id]), Fact_Orders[pizza_id])
)

Multi Item Orders = 
CALCULATE(
    DISTINCTCOUNT(Fact_Orders[order_id]),
    FILTER(
        VALUES(Fact_Orders[order_id]),
        CALCULATE(DISTINCTCOUNT(Fact_Orders[pizza_id])) > 1
    )
)
```

---

## Dashboard Pages

**Page 1 — Pizza Sales Overview**
- 5 KPI cards: Revenue, Total Orders, Total Quantity, Avg Order Value, Avg Pizzas per Order
- Revenue trend by month (with drill-down to week)
- Orders by day of week and by hour
- Daily revenue anomaly detection with annotations
- Category slicer

**Page 2 — Product Performance**
- Revenue and order ranking by category
- Top 5 and Bottom 5 pizzas by Revenue and Quantity
- Size distribution by category (S → M → L → XL → XXL)

**Page 3 — Ingredient & Order Analysis**
- Top 10 ingredient popularity by category
- Price vs Quantity scatter chart with trend line
- Single vs Multi-item orders donut chart
- Average minutes between orders card

---

## Repository Structure
```
pizza-sales-powerbi/
├── README.md
├── screenshots/
│   ├── overview.png
│   ├── product.png
│   └── ingredient.png
├── PowerBI.pbix                -- Power BI dashboard file
├── Report_for_PowerBI.pdf      -- Business findings and recommendations
└── data/
    ├── data_pizza.csv          -- Raw transaction data
    └── data_dictionary.xlsx    -- Field descriptions
```

---

## How to View
Open `PowerBI.pbix` in Power BI Desktop (free download at powerbi.microsoft.com)

The data source is embedded — no additional setup required.
