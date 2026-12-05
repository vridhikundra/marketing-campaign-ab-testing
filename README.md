# Marketing Campaign Effectiveness Using A/B Testing

## Project Overview

An end-to-end statistical analysis project evaluating
the effectiveness of a new credit card marketing campaign
through randomized A/B testing.

## Business Objective

Determine whether a new marketing campaign significantly
improves credit card application conversion rates and
estimate its potential business impact.

## Dataset

- 8,000 synthetic customers
- 4,043 control customers
- 3,957 treatment customers
- Binary conversion outcomes
- Assumed 14-day observation window
- No actual or confidential American Express data

## Technologies Used

Python, SQL, Pandas, NumPy, Matplotlib,
Seaborn, SciPy, Statsmodels and SQLite.

## Experimental Design

| Parameter | Value |
|---|---|
| Expected Allocation | 50:50 |
| Baseline Conversion | 8% |
| Target Conversion | 10% |
| Significance Level | 5% |
| Desired Power | 80% |
| Planned Power | 87.90% |
| Minimum Sample Per Group | 3,205 |
| Total Sample | 8,000 |
| Test Type | Two-sided |

## Methodology

1. Experimental design
2. Sample size and power analysis
3. Synthetic dataset generation
4. Data quality assessment
5. SQL campaign analysis
6. Exploratory data analysis
7. Sample ratio mismatch testing
8. Two-proportion Z-test
9. Chi-square test of independence
10. Confidence interval estimation
11. Effect size and uplift analysis
12. Business impact estimation

## Campaign Performance

| Metric | Control A | Treatment B |
|---|---:|---:|
| Customers | 4,043 | 3,957 |
| Conversions | 317 | 392 |
| Conversion Rate | 7.84% | 9.91% |

## Conversion Rate Visualization

![Conversion Rates](figures/conversion_confidence_intervals.png)

Error bars represent 95% Wilson confidence intervals.

## Statistical Results

| Metric | Result |
|---|---:|
| SRM P-value | 0.3363 |
| Z-statistic | 3.2505 |
| Z-test P-value | 0.001152 |
| Chi-square Statistic | 10.5656 |
| Absolute Uplift | 2.0658 pp |
| Relative Uplift | 26.3469% |
| Relative Risk | 1.2635 |
| Cohen's h | 0.0728 |

## Confidence Intervals

- Absolute uplift: 0.82 to 3.32 percentage points
- Relative uplift: 9.69% to 45.54%

The absolute uplift interval excludes zero.

The Z-test and uncorrected Pearson chi-square test
are mathematically equivalent for this experiment.

## Projected Business Impact

Hypothetical rollout to 100,000 eligible customers:

- Existing campaign expected applications: 7,841
- New campaign expected applications: 9,906
- Additional expected applications: 2,066
- 95% interval for expected gain: 820 to 3,316

Additional applications are calculated before rounding.

## Business Recommendations

Conduct a real randomized controlled experiment before
implementation. Consider phased rollout if the real
experiment confirms the improvement.

Monitor campaign costs, approval rates, customer quality
and profitability.

## Limitations

The data is synthetic and the treatment effect was
intentionally simulated.

Statistical significance does not guarantee commercial
profitability or real-world campaign effectiveness.

Rollout projections assume that conversion rates
generalize to the larger customer population.

The reported interval describes uncertainty in expected
incremental applications, not future realized outcomes.

No actual or confidential American Express data was used.

## Project Files

- Marketing_Campaign_AB_Testing.ipynb
- ab_testing_data.csv
- campaign_summary.csv
- uplift_summary.csv
- statistical_results.csv
- business_impact.csv
- requirements.txt
- figures/conversion_confidence_intervals.png

## How to Run

1. Open the notebook in Google Colab.
2. Install dependencies from requirements.txt if needed.
3. Run all notebook cells sequentially.
4. Review the statistical analysis and recommendations.