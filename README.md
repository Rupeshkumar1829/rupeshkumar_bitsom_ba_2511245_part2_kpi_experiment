# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

**Student:** Rupesh Kumar  
**Repository:** `rupeshkumar_part2_kpi_experiment`

---

## Business Context

A subscription-based digital product company ran an A/B experiment to evaluate a newly designed onboarding and activation campaign. Users were split into two groups:

- **Control:** Existing onboarding experience
- **Treatment:** New campaign experience

The central business question: *Should the new campaign be launched to all users?*

This repository contains the full analytical pipeline — from raw data cleaning through hypothesis testing to a final recommendation supported by evidence.

---

## Dataset Description

**File:** `data/campaign_experiment_data.xlsx`  
**Raw rows:** 1,408 | **Post-cleaning rows:** 1,400 (8 duplicates removed)  
**Columns:** 16

| Column | Type | Description |
|---|---|---|
| user_id | String | Unique user identifier |
| signup_date | Date | Date of signup |
| experiment_group | String | Control or Treatment |
| region | String | Geographic region (North/South/East/West) |
| device_type | String | Desktop / Mobile / Tablet |
| traffic_source | String | Email / Organic / Paid Search / Referral / Social |
| plan_type | String | Basic / Free / Premium |
| visited_landing_page | Binary | 1 = visited, 0 = did not |
| started_trial | Binary | 1 = trial started |
| completed_onboarding | Binary | 1 = onboarding complete |
| converted_to_paid | Binary | **1 = paid subscriber (North Star target)** |
| revenue_30d | Float | Revenue generated in 30 days |
| support_tickets_30d | Integer | Support tickets submitted |
| refund_requested | Binary | 1 = refund issued |
| days_to_convert | Float | Days between signup and conversion (NaN for non-converters) |
| engagement_score | Float | Product engagement index |

---

## North Star Metric

**Selected North Star: Paid Conversion Rate**

`Paid Conversion Rate = (Users who converted to paid) / (Total users in group)`

This metric was chosen because it directly measures the business outcome the campaign was designed to drive. Intermediate metrics like trial starts or engagement scores only matter if they ultimately result in paying subscribers. All other metrics in this analysis serve as supporting indicators or guardrails.

**Risks of blind optimization:** Over-indexing on conversion rate without guardrails could attract low-intent users who convert and immediately refund, or create an onboarding experience that overwhelms support capacity.

---

## KPI Tree Summary

The KPI tree (see `outputs/kpi_tree.png`) organizes the North Star into three primary drivers:

1. **Funnel Progression** — tracks user movement from landing page → trial → onboarding → paid
   - Sub-drivers: Landing Page Visit Rate, Trial Start Rate, Onboarding Completion Rate
2. **Revenue Quality** — measures the economic value of conversions
   - Sub-drivers: ARPU, ARPC (Revenue per Converted User), Refund Rate
3. **User Experience** — tracks engagement depth and post-signup friction
   - Sub-drivers: Engagement Score, Support Ticket Rate, Days to Convert

**Guardrail Metrics:**
- Refund Rate (must stay below 1%)
- Support Ticket Rate (must not exceed 2× control level)
- Revenue per Converted User (must reflect genuine value, not outlier distortion)

---

## Data Cleaning & Preparation

Documented in `analysis/experiment_analysis.xlsx → Data_Quality_Report` tab.

| Check | Finding | Action |
|---|---|---|
| Raw row count | 1,408 rows | Baseline recorded |
| Duplicate user IDs | 8 duplicates | Removed (kept first occurrence) → 1,400 rows |
| Missing: device_type | 18 nulls | Filled with 'Unknown' |
| Missing: traffic_source | 24 nulls | Filled with 'Unknown' |
| Missing: engagement_score | 14 nulls | Imputed with column median |
| Missing: days_to_convert | 1,336 nulls | Structural — non-converters naturally have no value |
| Invalid binary values | None found | No action required |
| Revenue outliers | Max Control = $8,610 | Retained; flagged in ARPC analysis |
| Group balance | Control=690, Treatment=710 | <3% imbalance — acceptable |
| Segment distribution | All segments present in both groups | No correction needed |

---

## Experiment Analysis Approach

1. Computed group-level rates for all 11 required metrics
2. Segment-level breakdown by: Region, Device Type, Plan Type
3. Identified North Star performance and guardrail status for each metric
4. Flagged outlier-driven distortions (ARPC in Control)
5. Verified all funnel stages improved directionally before testing the endpoint

---

## Hypothesis Test Summary

**Test:** Two-Proportion One-Tailed Z-Test  
**Metric tested:** Paid Conversion Rate

| Parameter | Value |
|---|---|
| H₀ | CVR_Treatment ≤ CVR_Control |
| H₁ | CVR_Treatment > CVR_Control |
| Control CVR | 3.19% (22/690) |
| Treatment CVR | 7.04% (50/710) |
| Z-Statistic | 3.264 |
| Critical Value (α=0.05, one-tail) | 1.6449 |
| p-value (one-tailed) | 0.000549 |
| **Decision** | **Reject H₀ — Treatment is significantly better** |

Relative lift: **+120.9%**. This result is significant at all standard thresholds (1%, 5%, 10%).

Full test documentation: `analysis/hypothesis_test_notes.md`

---

## Guardrail Metrics Considered

| Guardrail | Control | Treatment | Assessment |
|---|---|---|---|
| Refund Rate | 0.00% | 0.42% | Monitor — low absolute value, not a blocker |
| Support Ticket Rate | 0.219/user | 0.372/user | Watch — needs Customer Success resourcing |
| Revenue per Converted User | $1,630 | $770 | Structural — Control inflated by a single $8,610 outlier |

No guardrail metric is severe enough to block launch. Total revenue in the Treatment group ($38,520) exceeds Control ($35,862), confirming net revenue improvement.

---

## Final Recommendation

**LAUNCH the campaign to all users.**

The campaign produces a statistically significant, economically meaningful improvement in the North Star metric. Guardrail risks are manageable with operational adjustments. Post-launch monitoring of refund rates and support volume is recommended for the first 60 days.

Full decision rationale: `outputs/recommendation_memo.md`

---

## Assumptions and Limitations

- Users were randomly assigned to groups (no self-selection bias assumed)
- 30-day observation window treated as complete for all users
- Revenue outlier in Control ($8,610) is a real transaction, retained without removal
- Novelty effect cannot be ruled out — 90-day cohort analysis recommended
- Segment-level differences (especially West region) may warrant separate experiments

---

## Screenshots Included

| File | Contents |
|---|---|
| `screenshots/summary_metrics.png` | Control vs Treatment summary table with all 11 metrics |
| `screenshots/hypothesis_test_output.png` | Z-test distribution visualization and test output table |
| `screenshots/kpi_tree_preview.png` | KPI tree showing North Star, drivers, sub-drivers, and guardrails |

---

## Repository Structure

```
part2_kpi_experiment/
├── data/
│   └── campaign_experiment_data.xlsx       # Raw experiment dataset
├── analysis/
│   ├── experiment_analysis.xlsx            # Cleaned data + quality report
│   └── hypothesis_test_notes.md            # Full hypothesis test documentation
├── outputs/
│   ├── kpi_tree.png                        # KPI tree visualization
│   ├── experiment_summary.xlsx             # Summary metrics, segments, test results
│   └── recommendation_memo.md             # Executive recommendation memo
├── screenshots/
│   ├── summary_metrics.png                 # Core metrics comparison table
│   ├── hypothesis_test_output.png          # Statistical test visualization
│   └── kpi_tree_preview.png               # KPI tree preview
└── README.md                               # This file
```
