<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:121212,100:F2C811&height=200&section=header&text=Adventure%20Works%20Power%20BI%20Dashboard&fontSize=38&fontColor=ffffff&fontAlignY=38&desc=Sales%2C%20profit%2C%20returns%2C%20products%20and%20customers&descSize=18&descAlignY=60&animation=fadeIn" alt="Adventure Works Power BI Dashboard" width="100%" />

An interactive Power BI report analyzing Adventure Works sales, profit, returns, products and customers from **January 2020 to June 2022**. The report combines a star-schema data model, DAX measures, month-over-month KPIs, field parameters and a what-if price adjustment scenario.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-2C5364?style=for-the-badge)

<br>

[Preview](#dashboard-preview) &nbsp;|&nbsp; [Key Results](#key-results) &nbsp;|&nbsp; [Insights](#main-insights) &nbsp;|&nbsp; [Report Pages](#report-pages) &nbsp;|&nbsp; [Data Model](#data-model) &nbsp;|&nbsp; [Tools](#tools-and-techniques) &nbsp;|&nbsp; [How to Use](#how-to-use) &nbsp;|&nbsp; [Author](#author)

</div>

<br>

## Dashboard Preview

### Executive Summary
<img src="images/executive-summary.png" alt="Executive Summary" width="100%" />

### Product Report
<img src="images/product-report.png" alt="Product Report" width="100%" />

### Customer Report
<img src="images/customer-report.png" alt="Customer Report" width="100%" />

---

## Key Results

<table width="100%">
  <tr>
    <td align="center" width="25%"><h3>$24.91M</h3><b>Total Revenue</b></td>
    <td align="center" width="25%"><h3>$10.46M</h3><b>Total Profit</b></td>
    <td align="center" width="25%"><h3>84,174</h3><b>Quantity Sold</b></td>
    <td align="center" width="25%"><h3>25,164</h3><b>Unique Orders</b></td>
  </tr>
  <tr>
    <td align="center"><h3>17,416</h3><b>Customers Who Purchased</b></td>
    <td align="center"><h3>$1,431</h3><b>Average Revenue per Customer</b></td>
    <td align="center"><h3>1,828</h3><b>Units Returned</b></td>
    <td align="center"><h3>2.17%</h3><b>Return Rate</b></td>
  </tr>
</table>

---

## Main Insights

<table width="100%">
  <tr>
    <td width="5%" align="center">1</td>
    <td><b>Bikes generated $23.64M</b>, about <b>94.9% of total revenue</b>, even though Accessories accounted for most units sold.</td>
  </tr>
  <tr>
    <td align="center">2</td>
    <td><b>Road Bikes</b> was the most profitable subcategory with <b>$4.37M profit</b>, followed by Mountain Bikes at <b>$3.93M</b>.</td>
  </tr>
  <tr>
    <td align="center">3</td>
    <td><b>Mountain-200 Black, 46</b> was the most profitable product, contributing <b>$571,633 profit</b>.</td>
  </tr>
  <tr>
    <td align="center">4</td>
    <td><b>North America</b> led all continents with <b>$9.71M revenue</b>, followed by Europe at <b>$7.79M</b> and Pacific at <b>$7.42M</b>.</td>
  </tr>
  <tr>
    <td align="center">5</td>
    <td>Customers with a <b>Bachelor's degree</b> generated the highest revenue by education level at <b>$8.42M</b>.</td>
  </tr>
  <tr>
    <td align="center">6</td>
    <td><b>Professional</b> was the highest-revenue occupation group at <b>$8.47M</b>.</td>
  </tr>
  <tr>
    <td align="center">7</td>
    <td>Clothing and Accessories sales begin in <b>July 2021</b> in the dataset, after which monthly unit volume increased sharply.</td>
  </tr>
</table>

---

## Report Pages

<table width="100%">
  <tr>
    <th align="left" width="22%">Page</th>
    <th align="left">What it shows</th>
  </tr>
  <tr>
    <td valign="top"><b>1. Executive Summary</b></td>
    <td>
      <ul>
        <li>Revenue, profit, quantity sold and return-rate KPI cards</li>
        <li>Month-over-month KPI visuals for revenue, units and return rate</li>
        <li>Monthly revenue trend</li>
        <li>Quantity sold by product category</li>
        <li>Top 10 products by profit</li>
        <li>Top and least performing product subcategories</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>2. Product Report</b></td>
    <td>
      <ul>
        <li>Latest-month gauge charts for revenue, profit and quantity sold, each compared with the previous month as target</li>
        <li>Field parameter to switch the main chart between revenue, profit, quantity sold, orders and quantity returned</li>
        <li>Monthly or weekly context switcher</li>
        <li>Continent-wise product analysis</li>
        <li>Product name slicer</li>
        <li>What-if price adjustment from <b>-100% to +95%</b></li>
        <li>Actual profit versus adjusted profit trend</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top"><b>3. Customer Report</b></td>
    <td>
      <ul>
        <li>Total customers and average revenue per customer</li>
        <li>Monthly customer trend</li>
        <li>Revenue by education level and occupation</li>
        <li>Top 25 customers by revenue</li>
        <li>Top performing customer and that customer's revenue, profit, units and orders</li>
      </ul>
    </td>
  </tr>
</table>

---

## Data Model

<table width="100%">
  <tr>
    <td align="center" width="25%"><h3>56,046</h3><b>Sales rows</b></td>
    <td align="center" width="25%"><h3>1,809</h3><b>Return rows</b></td>
    <td align="center" width="25%"><h3>295</h3><b>Products</b></td>
    <td align="center" width="25%"><h3>18,148</h3><b>Customer records</b></td>
  </tr>
</table>

Sales and returns connect to product, customer, territory and calendar lookup tables in a star-schema style model.

Main tables:

- `Sales Data`
- `Returns Data`
- `Product Lookup`
- `Product Subcategories Lookup`
- `Product Categories Lookup`
- `Customer Lookup`
- `Territory Lookup`
- `Calendar Lookup`
- `Measure_Table`
- Field parameter and what-if parameter tables

---

## Tools and Techniques

- Power BI Desktop
- Power Query
- DAX measures using `SUMX`, `RELATED`, `CALCULATE`, `DIVIDE` and `DISTINCTCOUNT`
- Time intelligence with `DATEADD` for month-over-month analysis
- Top N visual-level filters
- Field parameters for dynamic chart measures and time context
- What-if parameter for adjusted revenue and profit scenarios
- KPI visuals, cards, line charts, donut charts, bar charts and matrix tables
- Custom report theme and branding

---

## How to Use

1. Download `Adventure-Works-Power-BI-Dashboard.pbix`.
2. Open it in Power BI Desktop.
3. Start with the **Executive Summary** page.
4. Use the Product Report slicers to change the chart measure, switch between monthly and weekly views, select a product, or test a price adjustment.
5. Use the Customer Report to explore customer segments and top customers.

---

## Project File

<table width="100%">
  <tr>
    <td width="45%"><code>Adventure-Works-Power-BI-Dashboard.pbix</code></td>
    <td>Complete Power BI report and data model</td>
  </tr>
  <tr>
    <td><code>images/</code></td>
    <td>Dashboard screenshots</td>
  </tr>
</table>

---

## License

This project is available under the [MIT License](LICENSE). The Adventure Works sample data belongs to its original source; the license applies to the report design, documentation and analysis work in this repository.

---

## Author

<div align="center">

**Mubarak Sharif**

Data Analyst

[LinkedIn](https://www.linkedin.com/in/mubarak-sharif) &nbsp;|&nbsp; [GitHub](https://github.com/Mubarak-Sharif) &nbsp;|&nbsp; [Portfolio](https://mubarak-sharif.github.io/)

</div>
