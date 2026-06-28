# Recommendation Memo

## Executive Summary

A/B experiment was conducted to evaluate whether a new onboarding and activation campaign improves user conversion and early engagement compared to the existing onboarding experience.

The analysis indicates that the Treatment group achieved a statistically significant improvement in Paid Conversion Rate and several supporting business metrics. And guardrail metrics also showed negative trends that should be considered before a full rollout.

---

# North Star Metric

**Paid Conversion Rate**

This metric directly measures the percentage of users who become paying customers and aligns with the company's revenue growth objective.

---

# KPI Tree Summary

The KPI Tree identifies Paid Conversion Rate as the North Star Metric supported by three primary  metrics,

- User Acquisition
- User Activation
- Customer Value

Supporting metrics include:

- Landing Page Visit Rate
- Traffic Source
- Trial Start Rate
- Onboarding Completion Rate
- Average Revenue Per User
- Average Revenue Per Converted User

Guardrail metrics include:

- Refund Rate
- Support Ticket Rate
- Average Days to Convert
- Engagement Score

---

# Experiment Results Summary

| Metric                     | Control | Treatment |
| -------------------------- | ------: | --------: |
| Paid Conversion Rate       |   3.19% |     7.04% |
| Landing Page Visit Rate    |  63.62% |    72.39% |
| Trial Start Rate           |  25.07% |    29.01% |
| Onboarding Completion Rate |  15.65% |    21.13% |
| Average Revenue Per User   |   51.97 |     54.25 |
| Engagement Score           |   57.03 |     62.94 |
| Average Days to Convert    |    8.86 |      6.40 |

---

# Hypothesis Test Interpretation

A one-tailed Two-Proportion Z-Test was performed using Paid Conversion Rate.

Results:

- Z Statistic = 3.2640
- P-value = 0.00055
- Significance Level = 0.05

Since the P-value is less than 0.05, the Null Hypothesis was rejected.

The improvement in Paid Conversion Rate is statistically significant.

---

# Guardrail Analysis

Positive Findings

- Higher Paid Conversion Rate
- Higher Engagement Score
- Faster Average Days to Convert
- Higher Average Revenue Per User

Risks Identified

- Support Ticket Rate increased from 14.78% to 24.79%.
- Average Revenue Per Converted User decreased from 1630.10 to 770.41.
- Refund Rate increased slightly from 0.00% to 0.42%.

These indicate that although the treatment improves conversion, additional customer support and revenue quality monitoring are required.

---

# Segment-Level Insights

Segment analysis across Region, Device Type, and Traffic Source showed generally balanced performance between Control and Treatment groups.

No major segment imbalance was observed that would invalidate the experiment results.

---

# Final Recommendation

**Recommendation: Launch only for selected segments.**

A phased rollout with continuous monitoring of guardrail metrics is recommended before expanding to all users.

---

# Risks and Limitations

- Missing values exist in Device Type, Traffic Source, and Engagement Score.
- Revenue distribution is highly skewed because most users generated zero revenue.
- Results represent a 30-day observation period only.
- Long-term customer retention was not measured.

---

# Next Steps

- Roll out the treatment to selected user segments.
- Monitor support ticket volume and refund rates.
- Track long-term customer retention and revenue quality.
- Continue A/B testing to optimise onboarding while reducing operational risks.
