
An interactive Power BI project for exploring dairy goods revenue, product performance, brands, locations, farm size, and sales channels. The dashboard presents high-level sales KPIs alongside product and regional views to support clear, data-informed analysis.

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-5B2D90)](https://learn.microsoft.com/power-query/)
[![DAX](https://img.shields.io/badge/DAX-Analytics-0078D4)](https://learn.microsoft.com/dax/)
[![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-2E8B57)](#technology-stack)

## Project Overview

This project uses an interactive, two-page Power BI dashboard to analyze dairy goods sales. It brings together revenue, quantity, brand, product, geographic, farm-size, and sales-channel views. Interactive slicers and filters let users explore the report by relevant dimensions.

The repository includes the Power BI report, source and cleaned CSV files, an exploratory analysis notebook, and supporting report exports. Dataset source details have not been confirmed; see [Dataset Description](#dataset-description).

## Business Objectives

- Monitor overall revenue and other supplied business KPIs.
- Compare revenue across months, years, brands, products, locations, farm sizes, and sales channels.
- Explore product quantities, packaging and storage dimensions, and product revenue trends.
- Provide interactive filtering to support focused analysis of the available data.

## Dataset Description

The repository includes `dairy_dataset.csv` and `cleaned_dairy_dataset.csv`. The available CSV schema includes fields relating to location, land area, cows, farm size, date, product and brand, quantity, price, value, shelf life, storage condition, production and expiration dates, stock, customer location, and sales channel.

The original dataset source and its licensing or attribution details are not specified in the repository. Add the source here when confirmed: **[Dataset source URL or attribution]**.

## Key Performance Indicators (KPIs)

| KPI | Reported value |
|---|---:|
| Total Revenue | ₹58.73 Million |
| Average Sales Life Days | 29.13 |
| Total Brands | 11 |
| Total Animals | 238K |
| Total Products | 4.325K |

Values are documented as supplied for this project. Metric definitions and calculation logic should be confirmed against the Power BI model before interpreting them beyond their displayed labels.

## Dashboard Features

- Two report pages for sales performance and advanced analysis.
- KPI cards for quick review of headline measures.
- Monthly and yearly revenue views.
- Comparisons by brand, product, sales channel, farm size, and location/state.
- Product quantity, packaging, and storage-condition analysis.
- Interactive Sales Channel and Farm Size slicers on the first page.
- Interactive Brand filters on the second page.
- A Brand vs State revenue matrix for cross-dimensional comparison.

## Dashboard Preview

Add report screenshots to the `screenshots/` directory using the filenames below.

### Page 1 — Sales Performance Dashboard

![Sales Performance Dashboard](screenshots/dashboard-page-1.png)

### Page 2 — Advanced Sales Analysis

![Advanced Sales Analysis](screenshots/dashboard-page-2.png)

## Visualizations Explained

### Page 1 — Sales Performance Dashboard

| Visual | What it presents |
|---|---|
| KPI Cards | Headline metrics including the project KPIs listed above. |
| Total Revenue by Month | Revenue organized by month to explore monthly performance. |
| Total Number of Cows by Farm Size | Cow counts compared across farm-size categories. |
| Revenue by Brand | Revenue comparison across brands. |
| Revenue by Year | Revenue organized by year. |
| Revenue by Sales Channel | Revenue comparison across sales channels. |
| Revenue by Farm Size | Revenue comparison across farm-size categories. |
| Revenue by Location / State | Geographic revenue comparison. |
| Product-Wise Revenue Analysis | Revenue comparison across products. |
| Sales Channel and Farm Size slicers | Filters for interactively narrowing the page analysis. |

### Page 2 — Advanced Sales Analysis

| Visual | What it presents |
|---|---|
| State-Wise Revenue Analysis | Revenue comparison by state. |
| Brand-Wise Performance | Performance comparison across brands. |
| Product Packaging and Storage Analysis | Product views by packaging and storage dimensions represented in the report. |
| Revenue and Quantity KPIs | Summary measures for revenue and quantity. |
| Product Quantity Distribution | Quantity comparison across products. |
| Brand vs State Revenue Matrix | Revenue by brand and state in a matrix layout. |
| Product-Wise Revenue Trends | Product revenue over the time dimension represented in the report. |
| Brand filters | Interactive filtering of the page by brand. |

## Technology Stack

| Technology | Use |
|---|---|
| Microsoft Power BI Desktop | Dashboard authoring and interactive report |
| Power Query | Data connection and query capabilities |
| DAX | Measures and calculations where applicable |
| Data Visualization | KPI cards, comparisons, trends, filters, and matrix views |
| Business Intelligence | Performance analysis and reporting |

## Key Business Insights

The verified project metrics report **₹58.73 million** in total revenue, **29.13** average sales life days, **11** brands, **238K** total animals, and **4.325K** total products. The dashboard provides views for comparing revenue and quantities across time, products, brands, sales channels, farm sizes, and locations.

No single top-performing brand, product, state, month, or sales channel is asserted here because a verified ranking or supporting result was not provided. Use the dashboard filters and visualizations to investigate those comparisons.

## Project Folder Structure

```text
dairy-goods-sales-analytics/
├── Busniness Analysis and Final report.pdf
├── Dairy Goods EDA Analysis.ipynb
├── Dairy Goods Sales Overview.pdf
├── Dairy Goods Sales new.pbix
├── Dairy Goods Sales new.pdf
├── Data Dictionary.pdf
├── KPI Analysis.pdf
├── LICENSE
├── Pivot.pdf
├── cleaned_dairy_dataset.csv
├── dairy_dataset.csv
├── dairy_premium_dashboard.pdf
├── dairy_premium_dashboard.xlsx
├── dairy_premium_dashboard1.pdf
├── trend Analysis.pdf
└── screenshots/
    ├── dashboard-page-1.png
    └── dashboard-page-2.png
```

The `screenshots/` directory and image files are placeholders for dashboard captures; add them to the repository to display the previews above.

## How to Run the Project

1. Download or clone the repository: `https://github.com/iam-vishal-kumar/dairy-goods-sales-analytics`.
2. Install or open **Microsoft Power BI Desktop**.
3. Open `Dairy Goods Sales new.pbix`.
4. If Power BI requests a data source location, point it to the appropriate included dataset file and confirm the report loads.
5. Use the slicers and filters to explore the two report pages.

## Skills Demonstrated

- Power BI report development and dashboard design
- Power Query and working with CSV data
- DAX and KPI-based reporting, where applicable
- Data visualization and comparative analysis
- Business intelligence storytelling
- Sales, product, brand, channel, and geographic analysis
- Technical documentation

## Future Improvements

- Add dashboard screenshots to the `screenshots/` directory.
- Document the dataset source, attribution, and metric definitions.
- Add verified findings for leading products, brands, states, and channels.
- Document the report's refresh and data-source configuration.
- Publish an online report link if sharing permissions allow.

## Author Information

**Author:** [iam-vishal-kumar](https://github.com/iam-vishal-kumar)  
**Project repository:** [dairy-goods-sales-analytics](https://github.com/iam-vishal-kumar/dairy-goods-sales-analytics)

## Connect With Me

- **GitHub:** [iam-vishal-kumar](https://github.com/iam-vishal-kumar)
- **LinkedIn:** [[Add LinkedIn profile UR](https://www.linkedin.com/in/vishal-kumar-8761022b0/)]

## Conclusion

This project demonstrates how an interactive Power BI report can organize dairy sales metrics into a practical, multi-page analytical experience. It brings together revenue and quantity views with product, brand, geographic, farm-size, and sales-channel comparisons, providing a foundation for further exploration and evidence-based business review.
