# Islam Md Monaim

**Data Analyst & Business Development | SQL · MySQL · R · Python · Tableau | Marketing, Commercial & Economic Analytics**

🌐 **Portfolio:** [islammonaim.me](https://islammonaim.me) · **LinkedIn:** [linkedin.com/in/md-monaim-islam-295928161](https://www.linkedin.com/in/md-monaim-islam-295928161/) · **Email:** monaimk07@gmail.com

I am a Berlin-based Data Analyst and commercial problem-solver transforming raw business and economic datasets into reliable data models, statistical evaluations, forecasts, and executive Tableau dashboards.

My perspective combines **hands-on commercial ownership** (co-founding a cross-border e-commerce venture and helping scale an operation in South Korea from 1 to 5 branches across ~20 sellers) with **academic training in International Trade (M.A., Ajou University — Dean's Award)** and **Data Science & Policy (M.Sc., Martin Luther University Halle-Wittenberg)**.

---

## Flagship Analytics Projects

### 1. [PuzzlePop — Mobile Game Marketing Analytics & A/B Experimentation](https://github.com/Monaim-knight/PuzzlePop)
**Business question:** How should a mobile-game business allocate paid acquisition budget across five channels and decide whether to roll out a new onboarding flow?

- Analyzed **188,820 ad delivery rows** and **102,941 installs** across 5 paid channels + organic ($105.0K spend, $1.15 blended CPI, 73.65% observed ROAS), identifying TikTok Ads as ROAS leader (88.58%) and Google App Campaigns as top player-quality channel ($1.17 ARPU, 6.01% payer rate).
- Evaluated an onboarding A/B experiment (**n = 40,988**): tutorial completion improved **+2.48 pp** (Z = 5.70, 95% CI `[+1.63, +3.33] pp`), while revenue per participant fell **-9.28%**, supporting a disciplined recommendation for continued controlled testing instead of full rollout.
- Delivered governed **MySQL** views and **3 interactive Tableau dashboards** (Marketing Overview, Campaign & Creative Optimization, Experiment Decision).
- **Stack:** `R` · `MySQL` · `SQL` · `Tableau` · `A/B Testing`

### 2. [Cost-Sensitive Card-Not-Present Fraud Detection & Review Triage](https://github.com/Monaim-knight/Fraud-Detection-System)
**Business question:** How can an e-commerce fraud team prioritize manual reviews to minimize total financial loss (missed fraud + review cost) without temporal leakage?

- Engineered **20 strictly point-in-time features** over a 120-day transaction book with chronological Train / Validation / Locked-Test splits and automated `pytest` validation.
- On **39,217 locked-test transactions**, validation-selected histogram gradient boosting captured **93.2% of fraudulent value** (80.6% recall, 51.3% precision) at **13.3 reviews/day**, reducing modelled loss from **$43,259 to $6,138 (-$37,121 / -85.8%)**.
- **Stack:** `Python` · `scikit-learn` · `Logistic Calibration` · `Pytest`

### 3. [Germany Export Competitiveness — 5-Year Global Trade Forecast (2025–2029)](https://github.com/Monaim-knight/Germany-s-Top-Export-Products-Global-Position-5-Year-Forecast)
**Business question:** How might Germany's global competitive position across four strategic HS2 export sectors evolve through 2029 compared to the USA and China?

- Evaluated Naive, Drift, and ETS time-series forecasts across **Pharmaceuticals, Machinery, Electrical Equipment, and Vehicles**, projecting a **~$910.5B** combined 2029 portfolio (~3.83% avg. growth; Vehicles ~8.07%, ~$315.2B, projected Rank #1).
- Built **MySQL** analytical/forecast tables and **3 interconnected Tableau dashboards** with parameter-driven sector deep dives and QA validation sheets.
- **Stack:** `R` · `MySQL` · `Time-Series Forecasting (ETS)` · `Tableau`

### 4. [Germany Energiewende — Energy Market Concentration & Social Impact (2013–2023)](https://github.com/Monaim-knight/germany-energiewende-market-social-impact)
**Business question:** How have Germany's renewable-electricity expansion and market concentration evolved alongside household electricity affordability across Europe?

- Automated ingestion of **8 official Eurostat API datasets** into a balanced **36-country panel (396 rows × 47 cols)** with SHA-256 provenance manifests, `pytest` contract tests, MySQL 8.0 staging/views, an executive Tableau dashboard, and a reproducible LaTeX report.
- Quantified Germany's **+26.7 pp** renewable share rise, **-16.9 pp** generation concentration drop, **+39.5%** household electricity price rise, and **+1.6 pp** widening energy-hardship gap for low-income households (2021–2023).
- **Stack:** `Python` · `R` · `MySQL 8.0` · `Eurostat API` · `Tableau` · `Pytest` · `LaTeX`

---

## How I Approach Analytics

1. **Decision First:** Frame the business decision, KPIs, and guardrails before selecting a method.
2. **Data Provenance & QA:** Audit grain, keys, duplicates, missingness, and leakage before modeling.
3. **Method Fit:** Apply SQL, statistical testing, forecasting, or ML matched to the question — not tool preference.
4. **Validation:** Cross-check transformations, assumptions, calibration, and dashboard totals.
5. **Actionable Communication:** Translate analytical findings, uncertainty, and trade-offs into clear stakeholder recommendations.

---

## Technical Toolkit

- **Programming & Databases:** SQL · MySQL · R (`tidyverse`, forecasting) · Python (`pandas`, `scikit-learn`, `pytest`)
- **BI & Visualization:** Tableau · Microsoft Excel · IBM SPSS · Google Analytics
- **Analytics Domains:** Marketing & Campaign Analytics (ROAS, CPI, CAC, CLV) · Funnel & Cohort Analysis · A/B Experimentation · Time-Series Forecasting · Unit Economics · Trade & Economic Analysis

---

## Connect

- **Portfolio Website:** [islammonaim.me](https://islammonaim.me)
- **LinkedIn:** [linkedin.com/in/md-monaim-islam-295928161](https://www.linkedin.com/in/md-monaim-islam-295928161/)
- **Kaggle:** [kaggle.com/monaimk](https://www.kaggle.com/monaimk)
- **ORCID:** [orcid.org/0009-0009-0151-9641](https://orcid.org/0009-0009-0151-9641)
- **Email:** monaimk07@gmail.com
