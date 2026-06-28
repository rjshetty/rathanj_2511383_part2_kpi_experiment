
# Hypothesis Test Notes

## Objective

The objective of this experiment is to determine whether the new onboarding and activation campaign (Treatment group) significantly improves the paid conversion rate compared to the existing onboarding experience (Control group).

---

## Primary Metric

Paid Conversion Rate

This metric was selected because it directly measures the business objective of increasing the number of users who become paying customers.

---

## Null Hypothesis (H₀)

There is no significant difference in the paid conversion rate between the Control group and the Treatment group.

H₀: pTreatment ≤ pControl

---

## Alternative Hypothesis (H₁)

The Treatment group has a significantly higher paid conversion rate than the Control group.

H₁: pTreatment > pControl

---

## Test Type

One-tailed Two-Proportion Z-Test

---

## Significance Level

α = 0.05

---

## Test Summary

| Metric          | Control | Treatment |
| --------------- | ------- | --------- |
| Total Users     | 690     | 710       |
| Converted Users | 22      | 50        |
| Conversion Rate | 3.19%   | 7.04%     |

---

## Test Results

Pooled Proportion = 5.10%

Standard Error = 0.0118

Z Statistic = 3.2640

P-value = 0.00055

---

## Decision Rule

If the P-value is less than 0.05, reject the Null Hypothesis.

Otherwise, fail to reject the Null Hypothesis.

---

## Decision

Since the P-value (0.00055) is less than the significance level (0.05), the Null Hypothesis is rejected.

---

## Business Interpretation

The analysis provides strong statistical evidence that the new onboarding campaign significantly improves the paid conversion rate.

However, business decisions should not rely only on conversion improvements. Guardrail metrics such as refund rate, support ticket rate, average revenue per converted user, engagement score, and days to convert should also be evaluated before recommending final descision.
