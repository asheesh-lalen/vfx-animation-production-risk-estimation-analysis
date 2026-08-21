# Production Estimation & Escalation Risk Analysis

## A Data Analytics Case Study

**Prepared by:** Asheesh Lalen

**Tools Used:** SQL • Python • Power BI

**Date:** 18th - 20th August 2026

---

## Executive Summary

VFX and animation studios rely on accurate hours estimation to plan shot-level work, manage budgets, and schedule artists effectively. This project analyzes production tracking data from a VFX/animation studio to identify the factors that most significantly drive estimation overruns and escalation risk.

Using Python for data cleaning and exploratory analysis, SQL for business validation, and Power BI for interactive reporting, the project investigates estimation accuracy across artist experience level, shot complexity, department, pipeline stage, and team size.

The analysis found that **artist experience level and shot complexity are the primary factors driving hours overruns and escalations**, and that these two factors compound rather than simply add together. Department, pipeline stage, and team size showed little to no meaningful impact on estimation accuracy or risk.

Based on these findings, the report recommends targeted assignment guardrails for inexperienced artists on complex shots, experience-based recalibration of estimation formulas, and deployment of a kickoff-time risk model as an early triage tool.

---

# Business Problem

VFX and animation studios plan shot-level work by estimating the hours each production stage will take. When actual hours diverge significantly from estimates, or a stage requires excessive revisions, the shot becomes "escalated" - a costly, disruptive event for scheduling, budgeting, and artist workload.

To support data-driven resourcing decisions, it is important to understand which factors most reliably predict estimation overruns and escalation, and whether high-risk shots can be identified before work begins rather than after problems have already occurred.

---

# Business Objectives

This project aims to answer the following business questions:

1. What is the overall accuracy of hours estimation across the studio, and where does it break down most?
2. Does artist experience level predict estimation accuracy and escalation risk?
3. How does shot complexity interact with experience level to drive overruns?
4. Do certain departments or pipeline stages carry disproportionate risk?
5. Does team size affect estimation accuracy or delivery risk?
6. What is the relationship between revision count and escalation, and can escalation status be used as an early-warning signal?
7. Can at-risk shots be predicted at kickoff, using only information known before work begins?

---

# Production Estimation Dashboard

Interactive Dashboard - Production Estimation & Risk Dashboard

![Operational Dashboard](../06_Dashboard/Production_Estimation_Dashboard.png)

---

## Dashboard Overview

The Production Estimation Dashboard provides a high-level view of studio-wide estimation accuracy and escalation risk, enabling stakeholders to monitor key performance indicators and identify the factors that drive overruns. The dashboard focuses on hours variance and escalation rate across experience level, shot complexity, and a combined high-risk segment, with interactive filtering by department, experience level, and complexity.

---

## Key Insights

### 1. Artist Experience Level Has the Greatest Impact on Estimation Accuracy

Analysis shows that hours overrun and escalation rate both increase sharply as artist experience decreases, making experience level the single strongest predictor of estimation risk in the dataset.

---

### 2. Shot Complexity Compounds Experience-Level Risk

High-complexity shots consistently show far larger overruns and escalation rates than Low or Medium-complexity shots, and this effect compounds when combined with lower artist experience rather than simply adding to it.

---

### 3. Department and Pipeline Stage Have Limited Influence

Although some departments show marginally higher variance, department and pipeline stage have only a minor overall impact compared to experience level and complexity, and were confirmed not to be meaningful risk factors.

---

### 4. Team Size Shows No Meaningful Relationship with Risk

Estimation variance and escalation rate remain essentially flat across all team sizes, indicating that the number of artists assigned to a shot is not a driver of estimation risk.

---

### 5. Escalation Status Is a Lagging Indicator, Not an Early-Warning Signal

Escalation is shown to be a deterministic function of revision count, meaning it can only be observed after a shot has already accumulated significant rework. A kickoff-time predictive model, built without this leakage, still identifies 80% of shots that go on to escalate.

---

## Expected Business Impact

Implementing these recommendations is expected to:

- Reduce average hours overrun on high-complexity shots.
- Lower the studio-wide escalation rate.
- Improve resourcing decisions through experience-aware assignment.
- Enable earlier intervention through kickoff-time risk flagging.
- Support faster and more informed production scheduling decisions.

---

# Conclusion

This project demonstrates an end-to-end data analytics workflow by combining business understanding, data cleaning, exploratory analysis, SQL validation, predictive modeling, and interactive dashboard development. Using Python, SQL, and Power BI, the analysis transformed raw production tracking data into meaningful business insights and actionable recommendations.

The findings highlight that artist experience level and shot complexity are the most significant drivers of estimation risk, and that they compound rather than simply add. By focusing resourcing and estimation-process improvements on these two factors, and deploying the kickoff-time risk model as a triage tool, the studio can make data-driven decisions that reduce overruns and escalations before they occur.

Beyond the analytical findings, this project showcases practical skills in data cleaning, exploratory data analysis, SQL querying, predictive modeling, dashboard design, business storytelling, and executive reporting, reflecting the complete lifecycle of a modern data analytics project.
