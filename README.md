# Estimating Risk Before It Happens: A Production Analytics Case Study for VFX/Animation Pipelines

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)


## Overview

This project analyzes 4,003 production stage records across 900 shots and 6 concurrent projects at a VFX/animation studio, investigating why hours estimates go wrong and whether at-risk shots can be flagged before work begins - not just explained in hindsight.

## The Problem

Studios plan shot-level work by estimating hours per production stage (Layout, Animation, Lighting, FX, Compositing). When actual hours diverge significantly from estimates, or a stage needs excessive revisions, the shot becomes "escalated" - a costly, disruptive event for scheduling, budgeting, and artist workload. This project set out to find out what actually drives that risk, and whether it's predictable in advance.

## Key Findings

- The studio overruns hours estimates by an average of **19.2%**, with only 30.8% of stages landing within a reasonable ±10% tolerance.
- That overrun is driven almost entirely by **artist experience level** and **shot complexity** - not department, pipeline stage, or team size, all of which showed flat, non-predictive risk profiles.
- The two real drivers **compound**: Junior artists on High-complexity shots escalate at **48.8%**, roughly 6x the rate of the safest pairing (Lead + Low complexity, 0.0%).
- Escalation itself is a **lagging indicator**, not an early-warning signal - it's a deterministic function of revision count reaching 4 or more, confirmed identically in both the pandas and SQL analysis.
- A kickoff-time-only predictive model - trained without any mid-production leakage - still achieves **0.852 ROC AUC** and catches **80% of true escalations**, confirming the risk is genuinely predictable before a single hour is logged.

## Recommendations

1. Require a Senior/Lead pairing or earlier review checkpoint for Junior/Mid-experience artists assigned to High-complexity shots.
2. Recalibrate hours estimation formulas by experience level, not a flat per-department standard.
3. Deploy the kickoff-time model as an assignment-time triage flag, not an automated hard gate.
4. Don't invest in department-specific or team-size-based interventions - both were tested directly and show no relationship with risk.

## Dashboard Preview

Interactive Dashboard - Production Estimation & Risk Dashboard

![Operational Dashboard](./06_Dashboard/Production_Estimation_Dashboard.png)

## Project Structure

```
01_Business_Understanding/      Project framing, objectives, business questions
02_Data_Cleaning/               Cleaning notebook + decision-log report
03_Data/                        Raw and cleaned datasets
04_Exploratory_Data_Analysis/   Full EDA notebook (7 business questions) + written report
05_SQL/                         SQLite database, SQL queries (7 business questions), written report
06_Dashboard/                   Power BI dashboard (.pbix)
07_Report/                      Final report and recommendations
```

## Tools Used

Python (pandas, scikit-learn) · SQL (SQLite) · Power BI · Jupyter

## Skills Demonstrated

- Business Understanding
- Data Cleaning & Preparation
- Exploratory Data Analysis (EDA)
- SQL Querying & Validation
- Data Visualization
- Power BI Dashboard Design
- DAX Measures
- Business Storytelling
- Executive Reporting

## Dataset

`production_tasks_raw.csv` - synthetic production tracking data: one row per shot × department stage, covering experience level, shot complexity, team size, estimated/actual hours, revision count, review cycle days, stage dates, and escalation status.

## License

This project is intended for educational and portfolio purposes.

## Author

Asheesh Lalen - [www.linkedin.com/in/asheesh-lalen]
