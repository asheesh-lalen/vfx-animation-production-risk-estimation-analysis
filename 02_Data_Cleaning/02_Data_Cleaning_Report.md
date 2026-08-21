# Data Cleaning Report

## Objective

The objective of this phase is to improve the quality of the raw production tracking dataset by addressing missing values, duplicate records, inconsistent formatting, incorrect data types, and invalid records, while preserving the integrity of the data for analysis.

## Cleaning Decision Log

| **Issue** | **Decision** | **Reason** | **Impact** |
|---|---|---|---|
| Exact duplicate rows (8 records, 0.2%) | Removed | Full duplicates of the same shot/department stage would double-count that stage's hours and revision data in any aggregation. | Dataset reduced from 4,023 to 4,015 rows; no analytical information lost. |
| Comma-decimal formatting in `estimated_hours`/`actual_hours` (1 record) | Standardized comma to period, converted to numeric | Likely a regional number-formatting artifact from data entry. Left as text, these columns cannot be used in any numeric analysis. | Both columns converted cleanly to `float64` with no data loss. |
| Missing `artist_id`, `estimated_hours`, or `actual_hours` (12 records, 0.3%) | Removed | These three fields are core inputs to every business question in this project (estimation accuracy, per-artist patterns). Imputing them would fabricate the data being studied; the volume affected is small enough that removal has negligible impact. | Dataset reduced to 4,003 rows. |
| Missing `hours_variance_pct` (1 record) / `review_cycle_days` (2 records) | Retained as `NaN` | These are secondary/derived fields. Removing whole rows over a single secondary field would discard otherwise-valid estimation data. | Preserves operational data; affected rows are simply excluded from analyses that specifically require these fields. |
| Inconsistent casing/whitespace in `department`, `artist_experience_level`, `shot_complexity`, `stage_escalated` (e.g. `' junior'`, `'MID '`, `' low'`, `'HIGH'`, `' lighting'`, `'ANIMATION '`, `'TRUE'`, `' false '`) | Trimmed whitespace, standardized to title case (with `FX` preserved as an abbreviation) | Formatting inconsistencies create duplicate categories representing the same business value, which would silently fragment groupings in any aggregation or chart. | Improves grouping accuracy and reporting consistency; category counts now correctly consolidate (e.g. all "Junior" variants grouped together). |
| Invalid `team_size_on_shot` (2 records: `0`, `-1`) | Kept in dataset; flagged via new `has_invalid_team_size` boolean column | A shot cannot have zero or negative team members - these are data-entry errors, not real values. Dropping the rows would lose valid data in every *other* column for that stage. | Rows remain available for all analyses that don't depend on team size; flagged out specifically for team-size-related analysis. |
| Invalid `revision_count` (1 record: `-2`) | Kept in dataset; flagged via new `has_invalid_revision_count` boolean column | Revision counts cannot be negative. Same reasoning as above - the rest of the row's data is still valid. | Row remains available for all analyses that don't depend on revision count; flagged out specifically where relevant. Note: a separate record with `revision_count = 11` was investigated and found to be a valid (if extreme) outlier, not an error - it was **not** flagged. |
| Invalid `stage_start_date` (1 record: `2026-13-05`, month 13 does not exist) | Corrected to `2026-02-13` | The previous stage on the same shot ended `2026-02-11`, making `2026-02-13` the only plausible intended date - most likely a day/month digit transposition at entry. This is a judgment call, documented here rather than silently applied. | Enables the row to be used in date-based analysis rather than being dropped or left unparseable. |
| `stage_start_date` after `stage_completion_date` (2 further records, plus the one above) | Kept in dataset; flagged via new `has_invalid_date_order` boolean column | Logically impossible stage timelines, but the hours/revision/escalation data in these rows is unaffected and still usable. | Rows remain available for all analyses that don't depend on stage duration; flagged out specifically for any duration-based analysis. |
| `hours_variance_pct` internal-consistency spot check (68 records, 1.7%, deviate by 1-2 percentage points from a straight recalculation) | Not corrected | Deviation is small and consistent with rounding at an earlier stage of the pipeline (this field is likely pre-computed upstream, not derived live). Not material to any analysis in this project. | Documented here for transparency; no rows affected. |
| `stage_escalated` derivation rule (`revision_count >= 4`) | Verified, not altered | Confirmed that escalation is a deterministic function of revision count in 100% of valid rows post-cleaning. This is an important finding for the analysis phase: escalation is a *lagging* indicator of revisions, not an independent risk signal, and must be excluded as a feature when building a kickoff-time predictive model to avoid data leakage. | No cleaning action; documented for use in EDA and modeling phases. |

## Summary

The raw dataset was systematically cleaned to improve consistency, reliability, and analytical readiness. Missing values were handled based on which fields are core to the project's business questions, rather than a blanket rule. Categorical variables were standardized to eliminate silent duplicate groupings. Structurally invalid values (impossible team sizes, negative revisions, broken date ordering) were **flagged rather than dropped**, preserving the rest of each row's valid data for analyses unaffected by the specific bad field - a small deliberate deviation from the previous project's "remove if critical" approach, chosen because these invalid values sit in secondary fields rather than the primary KPIs.

The cleaned dataset (4,003 rows × 20 columns, including 3 new validity-flag columns) is now suitable for exploratory data analysis, SQL querying, feature engineering, predictive modeling, and dashboard development while maintaining full traceability of every cleaning decision.

## Final Validation

- Zero duplicate rows remain.
- Zero missing values in `artist_id`, `estimated_hours`, `actual_hours`.
- All categorical fields standardized to consistent casing with 4-5 clean unique values each.
- `stage_start_date` / `stage_completion_date` converted to proper datetime types.
- Escalation rule (`revision_count >= 4` ⇔ `stage_escalated`) holds on 100% of the cleaned dataset (4,003 / 4,003 rows).
