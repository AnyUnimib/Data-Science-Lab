<div align="center">

# Freedom in the World

**An Empirical Study of Digital, Gender, and Educational Influences on Political Rights & Civil Liberties**

![Made with Python](https://img.shields.io/badge/Made%20with-Python-3776AB?logo=python&logoColor=white)
![Analysis](https://img.shields.io/badge/Analysis-Regression%20%7C%20Mixed--Effects%20%7C%20ML-informational)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

</div>

---

## 📖 Overview

Using Freedom House's flagship *Freedom in the World* panel dataset, enriched with World Bank socio-economic indicators, this project empirically investigates three questions about what shapes democratic freedoms globally:

1. **Does internet penetration affect freedom of expression?**
2. **Does female labor force participation correlate with stronger women's rights?**
3. **Do higher education levels predict greater academic freedom?**

Each question is addressed through its own analytical pipeline — descriptive analysis, correlation, regression, and (for the internet question) machine learning — combining Freedom House's political/civil liberties indicators with external World Bank data.

<br>

## 🗂️ Data

| | Base Dataset | Enriched Dataset |
|---|---|---|
| **Period** | 2013–2025 (13 editions) | 2013–2023 |
| **Observations** | 2,723 country-years | 2,156 country-years |
| **Countries/Territories** | 209 | 196 |
| **Variables** | 44 | 47 |
| **Source** | Freedom House | + World Bank indicators |

**Core Freedom House indicators:** Political Rights (PR) and Civil Liberties (CL) ratings (1–7), seven disaggregated category scores A–G (0–16, e.g. D = Freedom of Expression, G = Personal Autonomy & Individual Rights), and overall status (Free / Partly Free / Not Free).

**Enrichment variables added from the World Bank:**

| Variable | Description |
|---|---|
| `Internet_Value` | Internet penetration rate (%) |
| `Female_LFPR` | Female labor force participation rate (%) |
| `Tertiary_Enroll_Rate` | Tertiary education enrollment rate (%) |

Enrichment involved country-name harmonization, median/mean imputation for missing values, and merging by `Country + Year`.

<br>

## 🔬 Methodology

| Category | Techniques |
|---|---|
| Descriptive analysis | Summary statistics, histograms, KDEs, boxplots by region/status |
| Correlation | Pearson correlation, partial correlation (controlling for confounders) |
| Regression | OLS with robust (HC3) standard errors, interaction terms, mixed-effects models (random intercepts by country), clustered standard errors |
| Diagnostics & validation | Residual analysis, RMSE/MAE, VIF, bootstrap confidence intervals (2,000 resamples) |
| Machine learning | Random Forest regression, permutation feature importance, partial dependence plots |

<br>

## 📊 Key Findings

### 1. Internet Penetration → Freedom of Expression (CL rating)
- Moderate negative correlation (**r = -0.404**)
- OLS: each 1-point rise in internet penetration lowers the CL rating by **0.027** (p < 0.001, R² = 0.163), confirmed by bootstrap validation
- Random Forest reveals a **non-linear, three-phase relationship** (stable → declining → partial recovery), but generalizes poorly out-of-sample (train R² = 0.556 vs. test R² = 0.051) — internet access is influential but heavily mediated by country-specific context (permutation importance = 0.509)

### 2. Female Labor Force Participation → Women's Rights (G score)
- Raw correlation **r = 0.43**, dropping to **r = 0.23** after controlling for political/civil liberties
- Mixed-effects model: female LFPR is a significant positive predictor of women's rights (**β = 0.017, p = 0.003**)
- The effect is **significantly stronger in Not Free countries** (interaction β = 0.017, p = 0.004), suggesting economic participation may partly compensate for restricted political freedoms
- Model explains 63.4% of variance (conditional R²), RMSE = 2.58

### 3. Tertiary Education → Academic Freedom (D3)
- Raw correlation is positive (r = 0.30), but turns **slightly negative (r = -0.24)** once political rights and civil liberties are controlled for
- Fixed-effects regression (country + year): enrollment rate is **not** a significant independent predictor of academic freedom (β = -0.003, p = 0.317)
- Political freedom status remains the dominant factor — Not Free countries score significantly lower than Free countries (β = -0.573, p = 0.004)
- Model R² = 0.955, but this is driven mainly by country/year fixed effects rather than enrollment itself

<br>

## 🧰 Tools & Packages

Python (Google Colab) · `pandas` · `numpy` · `matplotlib` · `seaborn` · `pingouin` · `statsmodels` · `scikit-learn` · `plotly`

<br>

## 📁 Repository Contents

```
├── Freedom_World.ipynb   # Full analysis notebook — data enrichment, EDA, modeling, ML
└── Freedom_World.pdf     # Formal written report with methodology and results
```

<br>

## 🌍 Data Sources

- Freedom House — [Freedom in the World](https://freedomhouse.org/report/freedom-world)
- World Bank — [World Development Indicators](https://data.worldbank.org/)

<br>

## ⚠️ Limitations

- Findings are correlational, not causal
- Internet access is measured as penetration, not accounting for content censorship
- Tertiary enrollment uses gross enrollment rates, which can exceed 100% and include reporting inconsistencies
- Dataset coverage ends in 2023–2025, before more recent political developments

<br>

---

<div align="center">

**Team:** Any Das · Mahnoor Fatima · Aarohi Mistry · Summan Gul
Data Science Lab — CDLM Data Science, Università degli Studi di Milano-Bicocca · A.Y. 2024/2025
Professors: M. Fattore, S. Gerli

</div>
