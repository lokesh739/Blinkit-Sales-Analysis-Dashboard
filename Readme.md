# Blinkit Analysis Dashboard

## 📌 Project Overview

The **Blinkit Analysis Dashboard** is built in **Power BI** to provide an interactive view of sales performance, customer satisfaction, and inventory distribution. It leverages key KPIs and visualizations to help stakeholders identify insights and opportunities for optimization.

---

## 🎯 Business Requirements

The dashboard addresses the following objectives:

1. **Total Sales** – Track overall revenue from items sold.
2. **Average Sales** – Measure the average revenue per transaction.
3. **Number of Items** – Count the total items sold.
4. **Average Rating** – Monitor customer satisfaction.
5. **Total Sales by Fat Content** – Analyze performance of Regular vs. Low Fat items.
6. **Total Sales by Item Type** – Identify which categories contribute most to revenue.
7. **Fat Content by Outlet** – Compare sales across outlets segmented by fat content.
8. **Sales by Outlet Establishment** – Evaluate sales by outlet age/type.
9. **Percentage of Sales by Outlet Size** – Measure correlation between store size and revenue.
10. **Sales by Outlet Location** – Assess geographic contribution to sales.
11. **All Metrics by Outlet Type** – Provide a comprehensive outlet-level view.

---

## 📊 Dashboard Features

- **KPI Cards:** Display key metrics (Total Sales, Average Sales, Number of Items, Avg Rating).
- **Interactive Filters (Slicers):** Outlet Location, Outlet Size, and Item Type.
- **Visuals:** Pie charts, bar charts, line charts, and donut charts providing multiple insights.

---

## 📄 Dashboard Pages

### **Page 1 – Sales & Performance Overview**

- Provides an overall view of KPIs and metrics across outlets, item types, and fat content.
- Contains slicers for interactive filtering.
- Includes the **Reset Slicers button** for quick navigation back to the default view.

### **Page 2 – Top & Bottom Analysis**

- Focused on **ranking performance**.
- Displays **Top 10 performing items/outlets** and **Bottom 10 performing items/outlets** based on total sales.
- Helps stakeholders quickly identify bestsellers and underperformers.
- Supports targeted decision-making for promotions, discounts, or inventory adjustments.

---

## 🔘 Reset Slicers Button (Added Feature)

To improve user experience, a **Reset All Slicers button** has been implemented:

1. Navigate to **Insert → Buttons → Blank**.
2. Add text label: *Reset Filters*.
3. Create a **Reset Bookmark**:
   - Set slicers to default (e.g., "All").
   - Save bookmark with **Data** option checked only.
4. Assign the bookmark to the button under **Action → Type: Bookmark**.
5. Clicking the button resets all slicers to their default state.

---

## 🚀 How to Use the Dashboard

1. Use slicers on the left panel to filter results by **Outlet Location**, **Outlet Size**, and **Item Type**.
2. Explore KPI cards for high-level insights.
3. Hover over charts for detailed values.
4. Use the **Reset Filters button** anytime to return to the default view.
5. Navigate across two pages:
   - **Page 1:** Overall sales performance by different dimensions.
   - **Page 2:** Top & Bottom analysis for quick identification of best and worst performers.