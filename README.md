AtliQ Mart – Supply Chain Analytics & Automation

Project Overview
![Workflow](Screenshots/workflow.png)

This project focuses on automating supply chain data processing and analyzing order fulfillment performance using workflow automation, cloud database management, and business analytics tools.

The workflow automatically receives CSV files through Gmail, extracts the data using n8n, and loads structured records into a Supabase PostgreSQL database. The stored data is then analyzed using Quadratic to generate supply chain KPIs and customer performance insights.

Project Objectives

- Automate CSV data extraction and database loading.
- Reduce manual data handling using n8n workflows.
- Store and organize supply chain data in PostgreSQL.
- Monitor order fulfillment and delivery performance.
- Identify top customers based on order value.
- Analyze OTIF, IF, and OT performance.

Technology Stack

- Google Cloud Console: Gmail API and OAuth configuration.
- Gmail: Receives CSV data files.
- n8n: Workflow automation and CSV processing.
- Supabase: Cloud PostgreSQL database.
- PostgreSQL: Structured data storage.
- Quadratic: Data analysis, KPI calculations, and dashboard reporting.

Project Architecture

Gmail → n8n Gmail Trigger → CSV Extraction → Supabase PostgreSQL → Quadratic Analytics → KPI Dashboard

Database Tables

The project uses the following tables:

1. dim_customers
2. dim_products
3. dim_targets_orders
4. fact_order_line
5. fact_orders_aggregate

Key Performance Indicators (KPIs)

The supply chain dashboard tracks:

1. Total Order Lines
2. Line Fill Rate
3. Volume Fill Rate
4. Total Orders
5. On-Time Delivery %
6. In-Full Delivery %
7. On-Time In-Full (OTIF) %

Customer Analysis

The project also includes:

- Top 5 customers based on order value.
- Top 5 customers in India based on order value.
- Customer name, customer ID, and city.
- Customer-level OTIF %, IF %, and OT %.

Key Insights

- Volume Fill Rate: 96.61%
- Line Fill Rate: 65.96%
- On-Time Delivery: 59.23%
- In-Full Delivery: 52.66%
- OTIF: 28.79%

The analysis highlights differences between quantity fulfillment, order-line fulfillment, and overall delivery performance.

Workflow Automation

The n8n workflow uses:

- Gmail Trigger to detect incoming emails.
- Extract from File nodes to process CSV attachments.
- PostgreSQL Insert nodes to load records into Supabase.

Business Value

- Reduces manual data processing.
- Automates data ingestion.
- Centralizes supply chain information.
- Improves visibility into delivery performance.
- Helps identify customer-level fulfillment issues.
- Supports data-driven business decisions.

Project Links

- Quadratic Dashboard: "View Supply Chain Analytics Dashboard" (https://app.quadratichq.com/file/fd3a4f01-a0ef-4782-8e69-852a76374bea) (Sign-in may be required)

- Supabase Database: "View PostgreSQL Database" (https://supabase.com/dashboard/project/qoohxpwwfrzdwbcsggyk/editor/17796?schema=public) (Project access required)   

Author

Vidhya S

Data Analyst | Supply Chain Analytics | Workflow Automation
