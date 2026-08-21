# Business Understanding

## Project
**Estimating Risk Before It Happens: A Production Analytics Case Study for VFX/Animation Pipelines**

## Background
Studios producing VFX and animation content plan shot-level work by estimating the hours each production stage (Layout, Animation, Lighting, FX, Compositing) will take. When actual hours diverge significantly from estimates, or when a stage requires excessive revisions, the shot becomes "escalated" - a costly, disruptive event for scheduling, budgeting, and artist workload.

This project analyzes 4,023 stage-level production records across 900 shots and 6 concurrent projects to understand why hours estimates go wrong, and to build a model that flags high-risk shots before work begins - while there's still time to intervene.

## Objective
1. Quantify how accurate hours estimation is across the studio, and identify the factors that most reliably predict overruns.
2. Understand escalation as an outcome - including its relationship to revision cycles - and identify realistic points of intervention.
3. Build a predictive model that flags high-risk shots at kickoff, using only information available before work starts (i.e., no data leakage from mid-production signals).
4. Translate findings into concrete resourcing and estimation-process recommendations.

## Business Questions
1. What is the overall accuracy of hours estimation across the studio, and where does it break down most?
2. Does artist experience level predict estimation accuracy and escalation risk?
3. How does shot complexity interact with experience level to drive overruns?
4. Do certain departments or pipeline stages carry disproportionate risk?
5. Does team size affect estimation accuracy or delivery risk?
6. What's the relationship between revision count and escalation - is escalation a leading or lagging indicator?
7. Can we predict at kickoff which shots are at high risk of overrun/escalation, using only what's known upfront?

## Dataset
- **Source:** `production_tasks_raw.csv` (raw/uncleaned)
- **Grain:** one row per shot × department stage
- **Size:** 4,023 rows, 900 unique shots, 6 projects, 5 departments, 45 artists
- **Key fields:** experience level, shot complexity, team size, estimated/actual hours, hours variance, revision count, review cycle days, stage dates, escalation flag

## Tools
SQL | Python (pandas, Jupyter) | Power BI

## Deliverables
- Cleaned dataset with a documented cleaning decision log
- Exploratory Data Analysis notebook (hypothesis-driven, per business question)
- Classification model predicting escalation risk at kickoff
- Power BI dashboard summarizing operational insights and model output
- Executive summary with actionable recommendations
