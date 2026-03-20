# E-Commerce Checkout Flow A/B Test Analysis

> Does a redesigned checkout page drive higher conversion rates? A full statistical analysis of 290,000 real users over 31 days.

---

## Business Problem

An e-commerce company tested a simplified checkout page (treatment) against their existing page (control) to determine whether the redesign would increase conversion rates. The stakes are high — a 1 percentage point lift at 1 million monthly visitors translates to **10,000 additional conversions** and approximately **$500,000 in incremental monthly revenue** (assuming $50 AOV).

---

## Dataset

- **Source:** [Kaggle — E-Commerce A/B Testing](https://www.kaggle.com/datasets/zhangluyuan/ab-testing)
- **Size:** 294,478 rows, real e-commerce data
- **Columns:** `user_id`, `timestamp`, `group` (control/treatment), `landing_page` (old/new), `converted` (0/1)
- **Duration:** 31 days

---

## Methodology

### 1. Data Cleaning
- Removed **1,895 contaminated users** who appeared in both control and treatment groups
- Identified **1,998 mismatched rows** where users saw the wrong page
- Verified no Sample Ratio Mismatch (SRM) — the 50/50 assignment split held as intended
- Maintained two datasets: ITT (Intent-to-Treat) as primary, PP (Per-Protocol) as sensitivity check

### 2. Power Analysis
- Baseline control CVR: **12.03%**
- Minimum Detectable Effect (MDE): **1 percentage point**
- Required sample size at 80% power: **17,204 per group**
- Actual sample size: **~145,000 per group** — experiment is 8x overpowered
- Actual MDE at 80% power: **0.34pp** — the experiment can detect very small effects

### 3. Statistical Testing
Four complementary tests were run to triangulate the conclusion:

| Test | Purpose |
|---|---|
| **Z-Test** | Difference in conversion rates — direction and magnitude |
| **Chi-Squared** | Association between group assignment and conversion |
| **Mann-Whitney U** | Non-parametric rank-based comparison — no distributional assumptions |
| **Bayesian A/B Test** | Direct probability that treatment outperforms control |

### 4. Segmented Analysis
- Weekly CVR trend analysis to test for novelty and primacy effects
- Lift tracked across all four weeks of the experiment

---

## Key Findings

- **The new page does not improve conversion rates.** All four statistical tests agree — the result is not significant (p ≈ 0.21 across frequentist tests)
- **Treatment marginally underperforms control** — observed lift of **-0.1531pp** (treatment CVR: 11.89% vs control CVR: 12.03%)
- **Bayesian analysis confirms weak evidence for the new page** — only 11.9% probability that treatment outperforms control
- **No primacy or novelty effect detected** — weekly trend analysis shows consistently negative lift across all four weeks, ruling out temporary adjustment effects
- **The negative lift is real, not noise** — but at -0.15pp it is well below the 1pp business threshold

---

## Business Recommendation

The new checkout page should **not be launched** in its current form. Four independent statistical tests and a weekly trend analysis consistently show the redesign fails to improve — and marginally hurts — conversion rates. Unlike a typical inconclusive A/B test, the stable week-over-week negative lift rules out the possibility that users simply need more time to adjust to the new page.

Before investing further in checkout redesign, the product team should identify specific, hypothesis-driven improvements — ideally tested on targeted user segments (by device type, traffic source, or new vs. returning users) rather than a full page replacement.

---

## Technologies Used

- **Python** — core analysis
- **Pandas** — data manipulation
- **Scipy** — statistical tests (Z-test, Chi-squared, Mann-Whitney U)
- **Statsmodels** — power analysis, proportions Z-test
- **NumPy** — Bayesian Monte Carlo simulation
- **Matplotlib** — visualisations

---

## How to Run

```bash
git clone <your-repo-url>
cd ab-testing-ecommerce
pip install -r requirements.txt
```

Download `ab_data.csv` from [Kaggle](https://www.kaggle.com/datasets/zhangluyuan/ab-testing) and place it in the project root, then:

```bash
jupyter notebook ab_testing_ecommerce.ipynb
```

---

## Project Structure

```
├── ab_testing_ecommerce.ipynb   # Main analysis notebook
├── ab_data.csv                  # Raw dataset (download from Kaggle)
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

---

## Requirements

```
pandas
numpy
scipy
statsmodels
matplotlib
jupyter
```
