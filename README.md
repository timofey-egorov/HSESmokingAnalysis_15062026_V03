# Smoking Trends in England: 1999 vs 2019
** Health Survey for England (HSE) **

---

## Business Problem

Smoking remains one of the leading causes of preventable death and disease in the world. Understanding how smoking rates have shifted over 20 years helps governments and healthcare providers allocate resources, evaluate the effectiveness of past anti-smoking campaigns, and identify groups that remain most at risk.

This project answers the research question:

> ** "Has the number of smokers decreased in the last 20 years in England?" **

---

## Stakeholders

- **UK Government / NHS** — uses HSE results to set health policy and spending priorities.
- **Public Health England** — monitors population-level trends and designs intervention programmes.
- **Researchers & Academics** — relies on HSE for longitudinal, nationally representative data.
- **Insurance & Pharmaceutical Industry** — factors smoking prevalence into risk models and drug development strategies.

---

## Data Overview

| | 1999 HSE | 2019 HSE |
|---|---|---|
| **Source** | UK Data Service (UKDA-4365) | UK Data Service (UKDA-8860) |
| **File format** | Stata (.dta) | Stata (.dta) |
| **Sample size** | 10,259 adults | 10,299 adults |
| **Collection method** | Interviewer visit + nurse visit | Interviewer visit + nurse visit |
| **Incentive** | £10 per participant | £10 per participant |

### Variables of Interest

| Variable | Type | Description | Categories |
|---|---|---|---|
| `cigst1` / `cigst1_19` | Nominal (4 categories) | Smoking status | 1 = Current cigarette smoker, 2 = Used to smoke regularly, 3 = Used to smoke occasionally, 4 = Never smoked |
| `sex` | Nominal (2 categories) | Biological sex | 1 = Male, 2 = Female |
| `age35g` | Ordinal (22 bands) | Age group (5-year bands from 16–19 to 90+) | 1 = 16–19 … 22 = 90+ |
| `origin2` | Nominal (9 categories) | Ethnic group | 1 = White British, 2–9 = other ethnic groups |
| `topqual3` | Ordinal (7 levels) | Highest educational qualification | 1 = Degree or equiv … 7 = No qualifications |
| `sclass` | Nominal (5 categories) | Social class | 1 = Professional, 2 = Managerial/Technical, 3 = Skilled, 4 = Semi-skilled, 5 = Unskilled |
| `cigdyal` / `cigdyal_19` | Continuous | Average cigarettes smoked per day | 0–60 |

---

## Data Cleaning & Preparation

### 1999 Dataset (`Cleaned1999_HSE_data.ipynb`)
- Loaded `.dta` file with `convert_categoricals=False` to retain numeric codes.
- Lowercased all column names for consistency.
- Selected 7 variables relevant to the research question.
- Removed respondents under 16 years old.
- Replaced coded missing values (`-1`, `-8`, `-9`) with `NaN`.
- Added a `year` column (value: `1999`) for later dataset merging.
- Renamed `cigst1` to a unified name for cross-year compatibility.

### 2019 Dataset (`Cleaned2019_HSE_data.ipynb`)
- Same pipeline as 1999 with two additional notes:
  - Source `.dta` file was located in the wrong folder (UKDA-4365 instead of UKDA-8860) — handled programmatically.
  - Smoking variable was renamed with `_19` suffix in 2019 (e.g. `cigst1_19`) — normalised to match 1999 naming.
- Added a `year` column (value: `2019`).

### Unification (`Unification1999_2019.ipynb`)
- Concatenated both cleaned datasets into a single DataFrame.
- Created a binary `smoker` column: `1` if current cigarette smoker, `0` if not.
- Final unified dataset: ~16,000 adult observations across both years.

---

## Analysis

### Method: Chi-Square Test of Independence

Both key variables (smoking status and survey year) are categorical. A Chi-Square test was selected because it tests whether two categorical variables are statistically independent — exactly the question being asked.

**Four assumptions were verified:**

1. Both variables are categorical. 
2. All observations are independent (standard HSE survey design assumption). 
3. Each observation falls into exactly one cell (mutually exclusive categories). 
4. Expected cell counts ≥ 5 for at least 80% of cells (confirmed via contingency table). 

### Hypotheses

- H₀: There is no difference in the proportion of smokers between 1999 and 2019.
- H₁: The proportion of smokers in 2019 is significantly lower than in 1999.

**Significance level:** α = 0.05

---

## Key Results

| Metric | 1999 | 2019 |
|---|---|---|
| **Current smokers** | 22.33% | 15.36% |
| **Never smoked** | 52.31% | 63.06% |
| **Used to smoke regularly** | 11.17% | 25.49% |
| **Used to smoke occasionally** | 3.44% | 6.84% |

**Chi-Square Statistic: 650.10 | p-value < 0.0001**

H₀ is rejected. The proportion of current smokers in England decreased significantly over the 20-year period, from 22.33% in 1999 to 15.36% in 2019 — a reduction of approximately 7 percentage points.

## Impact & Interpretation

The significant decline in smoking rates reflects the cumulative effect of two decades of public health policy in England. However, the higher smoking rates among lower social classes and certain demographic groups indicates that universal campaigns alone are insufficient.

---

## Limitations

- HSE data is self-reported, introducing potential biasing.
- Different individuals were surveyed in each year.
- Missing values were dropped, which may introduce selection bias.
- The survey excludes special places, such as prison or health care houses.

---

## Tools Used

| Tool | Purpose |
|---|---|
| Python (numpy, pandas, scipy, matplotlib) | Data cleaning, merging, statistical testing, visualisation |
| Jupyter Notebooks | Analysis |
| Tableau | Visualisation |
| Chi-Square test (`scipy.stats.chi2_contingency`) | Hypothesis testing |

---

