# Design and Implementation of a Ticket Sales Data Mart
**Author:** Siddik Shaik  
## Overview
This project demonstrates the **design and implementation of a Ticket Sales Data Mart** using a **Star Schema architecture** to support analytical and reporting requirements. The data mart is built to enable efficient OLAP-style queries on ticket sales, revenue, customer behavior, theatre performance, and time-based trends.

## Objectives
- Design a dimensional data model using a star schema
- Implement fact and dimension tables with integrity constraints
- Perform ETL from OLTP source systems into the data mart
- Enable fast, simplified analytical queries
- Compare OLTP systems with Data Mart architecture for BI use cases

## Star Schema Design
- **Fact Table:** Ticket Sales  
- **Dimension Tables:**
  - Production
  - Theatre
  - Client
  - Time  

The schema supports analysis by **what was sold, where, when, and to whom**.

## Granularity
- One row per **ticket purchase**
- Enables flexible aggregation across time, location, production, and customer dimensions

## ETL Process
- Data extracted from OLTP source tables
- Transformed into dimensionally modeled structures
- Loaded into fact and dimension tables using Oracle SQL
- ETL validated through row-count verification

## Analytical Queries
The data mart supports simplified and high-performance queries such as:
- Total spending per client
- Revenue per production
- Purchase count by county

These queries are compared against OLTP equivalents to highlight performance and usability improvements.

## OLTP vs Data Mart
- **OLTP:** Normalized, transaction-focused, complex joins
- **Data Mart:** Denormalized, analytics-focused, faster aggregations
- Data Mart is better suited for reporting, dashboards, and decision support

## Tools & Technologies
- Oracle SQL
- Dimensional Modeling
- Star Schema
- ETL (Extract, Transform, Load)
- Data Warehousing & Business Intelligence

## Conclusion
This project shows how a star schema–based data mart significantly improves query simplicity, performance, and analytical power compared to traditional OLTP systems, making it ideal for business intelligence and decision-making.
