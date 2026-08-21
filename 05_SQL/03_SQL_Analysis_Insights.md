# SQL Analysis Report

## Objective

This report re-answers the project's 7 business questions using SQL directly against the cleaned dataset, loaded into a local SQLite database (`production_tasks.db`). All results were cross-checked against the pandas EDA notebook and match closely (small rounding differences are expected and explained below).

## Setup

The cleaned CSV (`production_tasks_cleaned.csv`) was loaded into a SQLite database using Python:

```python
import pandas as pd
import sqlite3

df = pd.read_csv("production_tasks_cleaned.csv")
df["stage_escalated"] = df["stage_escalated"].astype(bool).astype(int)  # SQLite has no true boolean type

conn = sqlite3.connect("production_tasks.db")
df.to_sql("production_tasks", conn, if_exists="replace", index=False)
conn.close()
```

A note on rounding: `hours_variance_pct` in the raw data has a small (~1.7% of rows) rounding discrepancy documented in the cleaning report. The SQL queries below use this original column directly, while the pandas EDA recalculated variance fresh from `actual_hours - estimated_hours`. Both are correct - they're just computed slightly differently, which explains the small (usually <0.5 point) differences between the two sets of results.

---

## Business Question 1 - Overall estimation accuracy

```sql
SELECT
    ROUND(AVG(hours_variance_pct), 1) AS avg_variance_pct,
    ROUND(AVG(CASE WHEN ABS(hours_variance_pct) <= 10 THEN 1 ELSE 0 END) * 100, 1) AS pct_within_10,
    ROUND(AVG(CASE WHEN hours_variance_pct > 20 THEN 1 ELSE 0 END) * 100, 1) AS pct_over_20
FROM production_tasks;
```

**Result:** Studio-wide average overrun of ~19%. Only ~31% of stages land within a ±10% tolerance, while ~40% overrun by more than 20%.

```sql
SELECT department, ROUND(AVG(hours_variance_pct), 1) AS avg_variance_pct, COUNT(*) AS n
FROM production_tasks
GROUP BY department
ORDER BY avg_variance_pct DESC;
```

**Result:** Department shows a narrow spread (18.4%-20.7%) - not a meaningful risk factor on its own.

---

## Business Question 2 - Experience level

```sql
SELECT
    artist_experience_level,
    ROUND(AVG(stage_escalated) * 100, 1) AS escalation_rate_pct,
    ROUND(AVG(revision_count), 2) AS avg_revisions,
    COUNT(*) AS n
FROM production_tasks
GROUP BY artist_experience_level
ORDER BY escalation_rate_pct DESC;
```

**Result:** Escalation rate climbs cleanly from Lead (0.8%) to Junior (23.1%). Experience level is a strong, consistent predictor of both escalation and revision count.

---

## Business Question 3 - Experience × complexity interaction

```sql
SELECT
    artist_experience_level,
    shot_complexity,
    ROUND(AVG(hours_variance_pct), 1) AS avg_variance_pct,
    ROUND(AVG(stage_escalated) * 100, 1) AS escalation_rate_pct,
    COUNT(*) AS n
FROM production_tasks
GROUP BY artist_experience_level, shot_complexity
ORDER BY avg_variance_pct DESC;
```

**Result:** The two factors compound rather than add. Junior + High complexity is the worst combination (50.8% overrun, 48.8% escalation), versus Lead + Low complexity as the safest (6.2% overrun, 0.0% escalation).

---

## Business Question 4 - Department and pipeline stage

```sql
SELECT department, ROUND(AVG(hours_variance_pct), 1) AS avg_variance_pct,
       ROUND(AVG(stage_escalated) * 100, 1) AS escalation_rate_pct, COUNT(*) AS n
FROM production_tasks GROUP BY department;

SELECT stage_order, ROUND(AVG(hours_variance_pct), 1) AS avg_variance_pct,
       ROUND(AVG(stage_escalated) * 100, 1) AS escalation_rate_pct, COUNT(*) AS n
FROM production_tasks GROUP BY stage_order;
```

**Result:** Both department and pipeline stage are flat across every value - confirmed not to be meaningful risk factors.

---

## Business Question 5 - Team size

```sql
SELECT
    team_size_on_shot,
    ROUND(AVG(hours_variance_pct), 1) AS avg_variance_pct,
    ROUND(AVG(stage_escalated) * 100, 1) AS escalation_rate_pct,
    COUNT(*) AS n
FROM production_tasks
WHERE has_invalid_team_size = 0
GROUP BY team_size_on_shot
ORDER BY team_size_on_shot;
```

**Result:** No trend across team sizes 1-8 (variance 17.8%-22.4%, escalation 7.3%-12.8%, no clear direction). SQLite has no built-in correlation function, so this group-level view is the SQL-native way of confirming what the pandas correlation coefficient (-0.009) already showed: essentially no relationship.

---

## Business Question 6 - Revision count vs. escalation

```sql
SELECT
    revision_count,
    ROUND(AVG(stage_escalated) * 100, 1) AS escalation_rate_pct,
    COUNT(*) AS n
FROM production_tasks
WHERE has_invalid_revision_count = 0
GROUP BY revision_count
ORDER BY revision_count;
```

**Result:** A hard 0% → 100% jump exactly at revision_count = 4, with no gray zone. Confirms escalation is a deterministic, derived flag - a lagging indicator, not an early-warning signal.

---

## Business Question 7 - Kickoff-time risk segment

```sql
SELECT
    CASE
        WHEN artist_experience_level IN ('Junior', 'Mid') AND shot_complexity = 'High'
        THEN 'High Risk Segment'
        ELSE 'Rest'
    END AS risk_segment,
    ROUND(AVG(stage_escalated) * 100, 1) AS escalation_rate_pct,
    ROUND(AVG(hours_variance_pct), 1) AS avg_variance_pct,
    COUNT(*) AS n
FROM production_tasks
GROUP BY risk_segment;
```

**Result:** A simple, explainable business rule (Junior/Mid experience + High complexity) isolates a segment that escalates at 34.4% versus 5.5% for everything else - a 6x risk concentration, achievable with a plain SQL query rather than a trained model.

---

## Conclusion

All 7 business questions were answered directly in SQL and cross-validated against the pandas EDA notebook. The findings are consistent across both tools: experience level and shot complexity are the studio's real risk drivers, they compound when combined, and department/team size are confirmed non-factors. Escalation itself is shown - in SQL, independently of the Python analysis — to be a purely derived, after-the-fact flag rather than a genuine early warning signal.