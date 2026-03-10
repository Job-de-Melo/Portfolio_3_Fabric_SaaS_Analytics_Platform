# Fabric SaaS Analytics Platform

End-to-end SaaS analytics platform built with Microsoft Fabric, implementing Medallion architecture, incremental pipelines and dimensional modelling.

---

# Project Overview

This project simulates the data platform of a global SaaS company called **Subscribely**.

Subscribely provides subscription management services for digital businesses and generates large volumes of operational data related to users, subscriptions and payments.

The objective of this project is to design and implement a modern analytics platform capable of transforming operational data into reliable analytical insights.

The solution demonstrates real-world data engineering practices using Microsoft Fabric.

---

# Architecture

The platform follows the **Medallion Architecture** pattern implemented in a Fabric Lakehouse.

---

Key architectural components:

- Fabric Lakehouse
- Data Pipelines for orchestration
- Notebooks for transformation
- Incremental ingestion strategy
- Control tables for pipeline state

---

# Source System

The project simulates an operational SaaS platform generating the following datasets:

- Users
- Plans
- Subscriptions
- Payments
- Usage Logs
- Churn Events

Synthetic data is generated to mimic a real production system and enable incremental ingestion scenarios.

---

# Data Model

The analytical layer implements a dimensional model designed for SaaS analytics.

Fact tables:

- Fact_Subscriptions
- Fact_Payments

Dimension tables:

- Dim_User
- Dim_Plan
- Dim_Date
- Dim_Country

This model supports analytical queries and business intelligence workloads.

---

# Key SaaS Metrics

The platform enables analysis of common SaaS business metrics:

- Monthly Recurring Revenue (MRR)
- Annual Recurring Revenue (ARR)
- Customer Churn Rate
- Customer Lifetime Value (LTV)
- Revenue by Country
- Cohort Retention Analysis

---

# Technologies

This project demonstrates a modern data engineering workflow using:

- Microsoft Fabric
- Lakehouse architecture
- Fabric Data Pipelines
- Python notebooks
- Incremental ingestion strategy
- Dimensional modelling

---

# Project Structure
---

# Skills Demonstrated

This project demonstrates key data engineering capabilities:

- Pipeline orchestration
- Incremental data ingestion
- Medallion architecture implementation
- Dimensional modelling
- Data transformation using notebooks
- Observability and monitoring of data pipelines

---

# Portfolio Context

This project is part of a broader Microsoft Fabric data engineering portfolio.

Portfolio projects:

1. Fabric Data Engineering Foundations  
2. Investment Data Platform  
3. SaaS Analytics Platform

Together these projects demonstrate the design and implementation of modern data platforms using Microsoft Fabric.
