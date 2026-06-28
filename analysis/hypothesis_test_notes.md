# Hypothesis Test Notes — Campaign Experiment

**Analyst:** Rupesh Kumar  
**Experiment:** Activation & Onboarding Campaign — Control vs Treatment  
**Date of Analysis:** June 2025

---

## 1. Metric Selected for Testing

**Paid Conversion Rate** — the proportion of users who successfully converted to a paid subscription within the 30-day observation window.

### Why This Metric?

Paid Conversion Rate is the North Star metric for this experiment. It directly captures whether the new campaign experience fulfills its core business promise: converting more users from free/trial status into revenue-generating subscribers.

All upstream metrics (landing page visits, trial starts, onboarding completions) are merely signals and intermediate checkpoints. They hold no standalone business value unless they ultimately result in a paying customer. Using ARPU or engagement score as the primary test target would be indirect; using funnel-stage metrics would be insufficient because a user who completes onboarding but never pays still contributes zero revenue.

---

## 2. Hypothesis Framing

| Element | Statement |
|---|---|
| **Null Hypothesis (H₀)** | Paid Conversion Rate for the Treatment group is less than or equal to that of the Control group (CVR_T ≤ CVR_C). The campaign has no positive effect. |
| **Alternate Hypothesis (H₁)** | Paid Conversion Rate for the Treatment group is strictly greater than that of the Control group (CVR_T > CVR_C). The campaign meaningfully improves conversion. |
| **Directionality** | One-tailed (right-sided) — we are only interested in improvement, not whether the treatment is simply different |
| **Significance Level (α)** | 0.05 (5% Type I error tolerance; 95% confidence) |

---

## 3. Test Method

**Two-Proportion One-Tailed Z-Test**

This test is appropriate because:
- Both groups are independent (random assignment, no overlap)
- The outcome is binary (converted = 1 / not converted = 0)
- Sample sizes are sufficiently large (n₁ = 690, n₂ = 710) for the Central Limit Theorem to apply
- We have a directional hypothesis (superiority testing)

### Test Formula

$$Z = \frac{\hat{p}_T - \hat{p}_C}{\sqrt{\hat{p}(1-\hat{p})\left(\frac{1}{n_C} + \frac{1}{n_T}\right)}}$$

Where:
- $\hat{p}_C$ = Control conversion rate
- $\hat{p}_T$ = Treatment conversion rate
- $\hat{p}$ = Pooled proportion = (total conversions) / (total users)
- $n_C$, $n_T$ = sample sizes

---

## 4. Test Inputs

| Input | Value |
|---|---|
| Control Sample Size (n_C) | 690 |
| Treatment Sample Size (n_T) | 710 |
| Control Conversions | 22 (3.19%) |
| Treatment Conversions | 50 (7.04%) |
| Pooled Proportion (p̂) | 0.051429 |
| Standard Error (SE) | 0.009571 |

---

## 5. Test Output

| Output | Value |
|---|---|
| Z-Statistic | **3.2640** |
| Critical Value (one-tailed, α=0.05) | 1.6449 |
| p-value (one-tailed) | **0.000549** |
| p-value (two-tailed) | 0.001099 |

---

## 6. Decision Rule

- If Z-statistic > Critical Value (1.6449) → Reject H₀
- If p-value < α (0.05) → Reject H₀

**Both conditions are satisfied:**
- Z = 3.264 >> 1.6449 ✓
- p = 0.000549 << 0.05 ✓

**Decision: Reject the Null Hypothesis**

---

## 7. Business Interpretation

The treatment group achieved a paid conversion rate of **7.04%**, compared to **3.19%** in the control group. This represents:

- **Absolute lift:** +3.85 percentage points
- **Relative lift:** +120.9% improvement in conversion rate
- **Statistical confidence:** 99.9%+ (p-value = 0.000549)

The result is not a statistical artefact. The probability of observing this difference by random chance alone is approximately **0.055%** — far below any reasonable significance threshold. The campaign activation experience is demonstrably and substantially superior to the existing onboarding flow.

This finding should be evaluated alongside guardrail metrics before a final launch decision is made (see `outputs/recommendation_memo.md`).

---

## 8. Assumptions and Limitations

- Users were randomly assigned to groups — no selection bias assumed
- The 30-day observation window is treated as complete for all users
- Revenue outliers in the Control group (max $8,610 vs Treatment max $2,660) are retained; they may inflate Control ARPC calculations
- The test does not account for network effects or user interactions across groups
- Days-to-convert data is structurally missing for non-converters and is not imputed
- Support ticket volume increase in treatment may be onboarding complexity, not dissatisfaction — requires qualitative follow-up
