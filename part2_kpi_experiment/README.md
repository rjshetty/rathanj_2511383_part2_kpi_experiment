
# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context

A subscription-based digital product company launched a new onboarding and activation campaign to improve user conversion and early engagement.

An A/B experiment was conducted where users were divided into two groups:

- **Control Group:** Existing onboarding experience
- **Treatment Group:** New onboarding campaign

The objective was to determine whether the new onboarding experience should be rolled out to all users based on data-driven analysis.

---

# Dataset Description

Dataset Name:

campaign_experiment_data.xlsx

The dataset contains user-level information including:

- User ID
- Experiment Group
- Region
- Device Type
- Traffic Source
- Plan Type
- Landing Page Visit
- Trial Start
- Onboarding Completion
- Paid Conversion
- Revenue (30 Days)
- Support Tickets
- Refund Requests
- Days to Convert
- Engagement Score

---

# Data Cleaning and Validation

The following validation checks were performed:

- Missing value analysis
- Group count verification
- Duplicate User ID detection and removal
- Binary value validation
- Revenue outlier analysis
- Segment distribution analysis across Region, Device Type, Traffic Source, and Plan Type

Eight duplicate records were removed before analysis.

---

# North Star Metric

**Paid Conversion Rate**

Supporting metrics include:

- Landing Page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate
- Average Revenue Per User
- Average Revenue Per Converted User
- Engagement Score

---

# KPI Tree Summary

The KPI Tree consists of:

### North Star Metric

- Paid Conversion Rate

### Primary KPI Drivers

- User Acquisition
- User Activation
- Customer Value

### Supporting Metrics

- Landing Page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate
- Average Revenue Per User
- Average Revenue Per Converted User

### Guardrail Metrics

- Refund Rate
- Support Ticket Rate
- Average Days to Convert
- Engagement Score

---

# Experiment Analysis Approach

The experiment compared Control and Treatment groups using the following KPIs:

- User Count
- Landing Page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate
- Paid Conversion Rate
- Average Revenue Per User
- Average Revenue Per Converted User
- Refund Rate
- Support Ticket Rate
- Average Engagement Score
- Average Days to Convert

Additional segment-level analysis was performed for:

- Region
- Device Type
- Traffic Source

---

# Hypothesis Test Summary

A One-Tailed Two-Proportion Z-Test was conducted using Paid Conversion Rate.

## Results

| Metric                    |      Value |
| ------------------------- | ---------: |
| Control Conversion Rate   |      3.19% |
| Treatment Conversion Rate |      7.04% |
| Z Statistic               |     3.2640 |
| P-value                   |    0.00055 |
| Significance Level        |       0.05 |
| Decision                  | Reject H₀ |

The results indicate that the Treatment group achieved a statistically significant improvement in Paid Conversion Rate.

---

# Guardrail Metrics

The following guardrail metrics were evaluated:

- Refund Rate
- Support Ticket Rate
- Average Days to Convert
- Average Revenue Per Converted User
- Engagement Score

Although the Treatment group improved conversion and engagement, it also showed increased support ticket rates and lower average revenue per converted user.

---

# Final Recommendation

**Recommendation: Launch only for selected segments.**

The experiment demonstrated statistically significant improvements in Paid Conversion Rate, engagement, and conversion speed.

---

# Assumptions

- Duplicate user records were removed before analysis.
- Binary columns contain only valid values (0 or 1).
- Revenue values represent the first 30 days after signup.
- Missing values were retained where appropriate and documented.
- Users were independently assigned to Control and Treatment groups.

---

# Limitations

- The analysis covers only a 30-day observation period.
- Long-term customer retention was not available.
- Revenue distribution is highly skewed because many users generated zero revenue.
- Missing values were present in Device Type, Traffic Source, and Engagement Score.

---

# Screenshots Included

- summary_metrics.png
- hypothesis_test_output.png
- kpi_tree_preview.png
