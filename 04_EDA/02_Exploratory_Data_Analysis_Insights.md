# Exploratory Data Analysis Report

## Objective

This report summarizes the findings from the pandas-based exploratory data analysis, which answered the project's 7 business questions on the cleaned production tracking dataset (4,003 stages across 900 shots and 6 projects).

## Setup

The cleaned dataset was loaded and dtypes were restored (since CSV round-trips lose type information):

```python
import pandas as pd
import numpy as np

df = pd.read_csv("production_tasks_cleaned.csv")
df["stage_escalated"] = df["stage_escalated"].astype(bool)
df["stage_start_date"] = pd.to_datetime(df["stage_start_date"])
df["stage_completion_date"] = pd.to_datetime(df["stage_completion_date"])
```

---

## Business Question 1 - Overall estimation accuracy

**Finding:** The studio overruns hours estimates by an average of **19.2%** (median 14.8%). Only **30.8%** of stages land within a reasonable ±10% tolerance, while **40.4%** overrun by more than 20%. Just 19.3% of stages come in under estimate - overrun is clearly the dominant pattern.

Breaking this down by dimension showed overrun is not evenly distributed: department spread is narrow (18.4%-20.7%), while experience level (8.3%-29.2%) and shot complexity (13.0%-33.6%) both show roughly 10x wider spreads.

**Insight:** This is not a department/pipeline-stage problem - it's a *who's doing the work, on what kind of shot* problem, which reframes the whole investigation toward experience level and complexity.

---

## Business Question 2 - Experience level

**Finding:** Experience level predicts both variance and escalation cleanly and monotonically:

| Level | Avg Variance % | Escalation Rate | Avg Revisions |
|---|---|---|---|
| Junior | +29.2% | 23.1% | 2.34 |
| Mid | +21.2% | 8.4% | 1.57 |
| Senior | +13.9% | 2.7% | 0.94 |
| Lead | +8.3% | 0.8% | 0.60 |

**Insight:** Junior artists escalate at nearly 29x the rate of Lead artists, against a studio-wide average of 9.0%. This is the strongest single risk factor found in the analysis.

---

## Business Question 3 - Experience × complexity interaction

**Finding:** The two factors compound rather than add:

| Experience | Low | Medium | High |
|---|---|---|---|
| Junior | +18.8% / 8.3% esc. | +27.0% / 23.3% esc. | **+50.9% / 48.8% esc.** |
| Lead | +6.2% / 0.0% esc. | +8.7% / 0.0% esc. | +12.2% / 3.9% esc. |

The gap between the worst combination (Junior + High) and best (Lead + Low) - 44.7 points of variance, 48.8 points of escalation - is far wider than either factor's individual spread, confirming compounding rather than additive risk.

**Insight:** Junior + High-complexity is a near-guaranteed escalation, and it's fully avoidable since both factors are known before a shot is assigned.

---

## Business Question 4 - Department and pipeline stage

**Finding:** Department shows no meaningful risk difference on any metric (variance 18.4%-20.7%, escalation 8.2%-9.7%, revisions 1.40-1.46). Pipeline stage order tells the same story. A mix check confirmed departments are staffed with near-identical experience-level and complexity compositions - ruling out a hidden confound.

**Insight:** Department and pipeline stage are confirmed non-factors, genuinely, not due to a masked variable. Resourcing interventions should be artist- and shot-level, not department-level.

---

## Business Question 5 - Team size

**Finding:** Team size shows essentially no relationship with either metric. Variance ranges narrowly (17.8%-22.4%) with no consistent direction; escalation rate ranges 7.3%-12.8% with no trend. Direct correlations confirm this numerically: team size vs. variance is **-0.009**, team size vs. escalation is **-0.024** - both essentially zero.

**Insight:** Team size is not a meaningful lever for reducing risk. Resourcing decisions should focus on *who* (experience) and *what* (complexity), not *how many* people are assigned.

---

## Business Question 6 - Revision count vs. escalation

**Finding:** The relationship is perfectly deterministic: 0% of stages escalate at 0-3 revisions, 100% escalate at 4+ revisions, with zero exceptions across all 4,003 rows. `revision_count` also correlates strongly (0.72) with `review_cycle_days`, reinforcing revisions as the true upstream driver.

**Insight:** Escalation is a **lagging indicator** - it only confirms a problem after 4+ revisions have already happened. It's useless as an early-warning signal and must be excluded (along with revision_count) from any kickoff-time predictive model to avoid data leakage.

---

## Business Question 7 - Kickoff-time risk model

**Finding:** A logistic regression model, trained only on pre-kickoff features (experience level, shot complexity, department, team size, estimated hours - with categorical variables one-hot encoded and the rare "escalated" class weighted more heavily), achieved:

- **ROC AUC: 0.852**
- **Recall on Escalated: 80%** (72 of 90 true escalations caught)
- **Precision on Escalated: 26%** (roughly 1 in 4 flagged shots actually escalates)

Model coefficients confirmed the same drivers found by hand: Lead/Senior experience and Low/Medium complexity strongly reduce predicted risk relative to the Junior/High baseline; department and team size barely move the prediction.

**Insight:** Not precise enough to be an automated gate, but well-suited as a triage tool - catching 80% of true escalations before a single hour is logged is a meaningful head start, even accounting for false positives.

---

## Executive Summary

The studio overruns hours estimates by an average of 19.2%, driven almost entirely by artist experience level and shot complexity - not department, pipeline stage, or team size, all of which showed flat risk profiles. These two real drivers compound: Junior artists on High-complexity shots escalate at 48.8%, roughly 6x the rate of the safest combination (Lead + Low complexity, 0.0%). Escalation itself is confirmed to be a lagging indicator, not an early-warning signal - it's a deterministic relabeling of revision count reaching 4. A kickoff-time-only predictive model, built without any mid-production leakage, still caught 80% of true escalations (0.852 ROC AUC), confirming the risk is genuinely predictable in advance, not just explainable after the fact.

## Final Recommendations

1. Introduce an assignment guardrail for Junior/Mid + High-complexity shot pairings - require senior pairing or an earlier review checkpoint.
2. Recalibrate estimation formulas by experience level rather than a flat per-department standard.
3. Deploy the kickoff-time risk model as a triage flag, not a hard gate.
4. Do not invest in department-specific or team-size-based interventions - both were tested directly and showed no relationship with risk.
5. Stop treating escalation status as an early-warning signal; monitor risk *inputs* (experience × complexity) instead.

## Conclusion

Production risk in this studio is concentrated in a specific, foreseeable combination - inexperienced artists assigned to complex work - and it compounds rather than adds. This pattern held consistently across every dimension tested, and a simple kickoff-time model recovered 80% of true escalations using only information known before a shot is ever scheduled. The path forward is smarter assignment before work starts, not more monitoring after it does.