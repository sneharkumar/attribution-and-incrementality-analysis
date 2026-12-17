# Beyond Last-Click
# Marketing Attribution & Incrementality Analysis

# Overview
Does the revenue credited to a marketing campaign reflect the additional revenue it actually generates?
This project compares three attribution models with a randomized holdout experiment to evaluate Paid Social campaign effectiveness for a fictional e-commerce company.

# Dataset
- 6 marketing channels
- 20,000 simulated customers
- 10,000 control customers
- 10,000 treatment customers
- $10,000 Paid Social campaign spend
Both attribution and incrementality analyses use the same customer dataset.

# Methodology
- **First-click attribution:** Assigns credit to the first marketing touchpoint.
- **Last-click attribution:** Assigns credit to the last marketing touchpoint.
- **Linear attribution:** Distributes credit equally across all touchpoints.
- **Incrementality testing:** Estimates additional conversions and revenue through a randomized holdout experiment.
- **Statistical testing:** Evaluates conversion lift using a chi-square test and a 95% confidence interval.

# Key Results
| Measurement | Conversions | Revenue | CPA | ROAS |
|---|---:|---:|---:|---:|
| First Click | 271 | $33,188.87 | $36.90 | 3.32x |
| Last Click | 301 | $36,113.91 | $33.22 | 3.61x |
| Linear | 283.50 | $34,449.77 | $35.27 | 3.44x |
| Incrementality | 156 | $20,055.58 | $64.10 | 2.01x |

# Experiment Results
- Control conversion rate: 8.04%
- Treatment conversion rate: 9.60%
- Absolute conversion lift: 1.56 percentage points
- Relative conversion lift: 19.40%
- Incremental conversions: 156
- 95% confidence interval for absolute lift: 0.77 to 2.35 percentage points
- Statistically significant conversion lift (p < 0.001)

# Visualization
<img width="970" height="255" alt="Screenshot 2026-12-06 at 13 31 27" src="https://github.com/user-attachments/assets/ab937ffe-ec5d-44d3-8a74-0137ec01c90a" />


# Key Findings
- All 3 attribution models reported higher revenue than the incrementality estimate.
- Last-click attributed revenue was ~80% higher than estimated incremental revenue.
- The revenue gap was $16,058.33.
- Incremental CPA was approximately 93% higher than last-click CPA.

# Business Takeaway
Attribution assigns credit. Incrementality estimates causal impact.
Relying solely on attribution may overestimate campaign effectiveness and lead to inefficient budget allocation. Incrementality testing provides additional evidence for marketing investment decisions.

# Tools
Python, Pandas, NumPy, SciPy, Matplotlib, Google Colab.

# How to Run
Open `marketing_attribution_incrementality_analysis.ipynb` in Google Colab and select **Run all**.

# Limitations
All data is synthetic, and the campaign effect is predefined. The results demonstrate marketing measurement methodology, not actual campaign performance. ROAS measures revenue relative to advertising spend, not profitability.
