# 🌍 Predicting Hourly $\text{PM}_{2.5}$ Air Pollution in 12 World Cities from Open Weather and Air-Quality Data

**Author:** Nurkeldi Sultanbekov  
**Course:** Option 2, Data Analysis Problem  
**Data Collected:** October 11, 2026 (UTC)  

---

## 📌 Abstract

This project models hourly fine particulate matter ($\text{PM}_{2.5}$, in $\mu\text{g/m}^3$) across **12 global cities** over a three-year period (**2023–2025**) using **315,360 hourly records** and **40 engineered predictors** gathered from the public Open-Meteo Historical Weather and Air-Quality APIs. 

Using a strict temporal train-test split (**2023–2024** for training, **2025** for testing), **Gradient Boosting with lagged $\text{PM}_{2.5}$ features** achieved the best performance with an **$\text{RMSE}$ of $6.48\ \mu\text{g/m}^3$** and **$R^2 = 0.967$** (compared to $\text{RMSE} = 35.97\ \mu\text{g/m}^3$ for the mean baseline). Linear models achieved $R^2 \approx 0.86$, while an uncalibrated log-target OLS model failed due to exponentiation amplification. Co-emitted pollutants ($\text{PM}_{10}$ and dust) dominate predictive importance, and absolute forecast errors are highest in heavily polluted cities such as **Delhi** and **Beijing**. Because the target comes from an atmospheric reanalysis model (Copernicus CAMS), results primarily reflect the underlying physical-chemical model dynamics.

---

## 🎯 1. Introduction & Motivation

Fine particulate matter ($\text{PM}_{2.5}$) is directly linked to premature mortality and respiratory illness, with exposure fluctuating hour by hour based on meteorology and local emissions. Accurate short-term concentration estimates help city health agencies, outdoor-event organizers, and vulnerable individuals (such as people with asthma) make timely decisions regarding health advisories, school closures, and outdoor exercise.

- **Objective:** Learn the mapping from observable weather, co-pollutants, calendar cycles, and geography to hourly $\text{PM}_{2.5}$ ($\mu\text{g/m}^3$).
- **Scope:** 12 diverse world cities (**Berlin, London, Paris, Madrid, Warsaw, Athens, Delhi, Beijing, Tokyo, Cairo, Mexico City, São Paulo**), spanning 26,304 hours per city (2023–2025).

---

## 📐 2. Theoretical Background

### Evaluation Metrics
- **Root Mean Squared Error:** $\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^n (y_i - \hat{y}_i)^2}$
- **Mean Absolute Error:** $\text{MAE} = \frac{1}{n}\sum_{i=1}^n |y_i - \hat{y}_i|$
- **Coefficient of Determination:** $R^2 = 1 - \frac{SS_{\text{res}}}{SS_{\text{tot}}}$

### Supervised & Unsupervised Methods
- **OLS / Ridge / Lasso:** Linear regression minimizing squared error; Ridge adds an $L_2$ penalty $\alpha\|\beta\|_2^2$ with closed-form solution $(X^\top X + \alpha I)^{-1}X^\top y$, while Lasso adds an $L_1$ penalty $\alpha\|\beta\|_1$ inducing feature sparsity.
- **Log-Target Transformation:** Fits $\log(1 + y)$ and maps predictions back via $\exp(\hat{y}) - 1$.
- **Random Forest & Gradient Boosting:** Tree ensembles; Gradient Boosting iteratively fits weak learners $h_m$ to negative gradients of squared loss: $F_m = F_{m-1} + \nu h_m$.
- **KNN Regression:** Inverse-distance weighted average $\hat{y}(x) = \sum_i w_i y_i$ over $k=15$ nearest neighbors ($w_i \propto 1/d_i$).
- **PCA & K-Means:** Eigen-decomposition of standardized weather covariance matrices followed by K-Means clustering ($\min \sum_k \sum_{x \in C_k} \|x - \mu_k\|^2$) to uncover synoptic weather regimes.
- **Statistical & Importance Tests:** Spearman rank correlation ($\rho$), Kruskal-Wallis $H$-test across cities, Mann-Whitney $U$-test (weekend vs. weekday), and Permutation Importance (mean drop in $R^2$ upon feature shuffling).

---

## 🛠️ 3. Data Collection, Cleaning & Feature Engineering

### Data Acquisition & Ethics
- **Source:** Open-Meteo Historical Weather API & Air Quality API (hourly GMT, Jan 1, 2023 – Dec 31, 2025; 315,648 raw rows).
- **Rate Limiting:** Custom resumable Python script (`requests`) with `1.5s` delays and exponential backoff on HTTP 429, staying well below Open-Meteo's 10,000 calls/day non-commercial limit (CC BY 4.0). No personal data was collected.
- **Compliance Note:** While `open-meteo.com/robots.txt` allows crawling, `archive-api.open-meteo.com/robots.txt` specifies `Disallow: /`. Data is strictly restricted to academic coursework pending instructor verification.

### Cleaning & Feature Sets
- **Cleaning:** Dropped `boundary_layer_height` (16.6% missing across Jan–Jun 2024 in all cities), deduplicated `(city, hour)` pairs, and removed the first 24-hour warm-up window (288 rows), yielding **315,360 clean rows**.
- **Feature Engineering (40 Predictors):**
  - Cyclical encodings (`sin`/`cos`) for wind direction, hour of day, and day of year, plus a weekend flag.
  - Rolling weather dynamics: 24h cumulative precipitation, 6h mean wind speed, 24h temperature delta, and 3h barometric pressure delta.
  - Autoregressive $\text{PM}_{2.5}$ lags: 1h lag, 24h lag, and 24h rolling mean.
- **Temporal Validation Split:**
  - **Train Set (2023–2024):** 210,240 rows
  - **Test Set (2025):** 105,120 rows
- **Predictor Configurations:**
  - `FA` (**37 features**): Same-hour weather, co-pollutants, calendar, and geography.
  - `FB` (**40 features**): `FA` + lagged $\text{PM}_{2.5}$ features.
  - `FW` (**29 features**): Weather, calendar, and geography only (excluding all chemical pollutants).

---

## 📊 4. Exploratory Data Analysis & Results

### Target Distribution ($\text{PM}_{2.5}$)
The target is heavily right-skewed ($\text{skewness} = 3.65$), with extreme pollution spikes pushing the mean well above the median:

| Statistic | $\text{PM}_{2.5}$ ($\mu\text{g/m}^3$) |
| :--- | :---: |
| **Count** | 315,360 |
| **Mean / SD** | 26.74 / 33.33 |
| **Median** | 15.60 |
| **90th / 99th Percentile** | 60.50 / 171.80 |
| **Maximum** | 459.10 |
| **Skewness** | 3.65 |
| **Share Above IQR Fence** | 9.3% |

- **City & Calendar Effects:** Kruskal-Wallis across the 12 cities confirms massive spatial heterogeneity ($H = 162,040, p < 10^{-16}$). Weekend vs. weekday differences are statistically significant due to sample size ($p = 1.1 \times 10^{-12}$) but negligible in practice (medians $15.1$ vs. $15.8\ \mu\text{g/m}^3$).
- **Correlations:** Spearman correlation shows $\text{PM}_{10}$ ($\rho = 0.97$), $\text{SO}_2$ ($\rho = 0.82$), and $\text{CO}$ ($\rho = 0.82$) strongly co-vary with $\text{PM}_{2.5}$, whereas wind speed and gusts show negative correlations ($\rho \approx -0.40$) due to atmospheric dispersion.

---

### 🏆 Model Comparison on 2025 Test Set

| Model ID & Description | RMSE ($\mu\text{g/m}^3$) | MAE ($\mu\text{g/m}^3$) | $R^2$ | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **M0:** Mean Baseline | 35.97 | 21.76 | -0.004 | Training set mean |
| **M1:** OLS (`FA`) | 13.60 | 6.50 | 0.857 | 37 features |
| **M2:** Ridge (`FA`) | 13.51 | 6.48 | 0.858 | $\alpha = 1000$, Time-Series CV |
| **M3:** Lasso (`FA`) | 13.88 | 6.73 | 0.851 | $\alpha = 0.05$ |
| **M4:** OLS, `log1p` Target (`FA`) | 730.65 | 29.27 | -413.1 | Failed (exponentiation blow-up) |
| **M5:** Random Forest (`FA`) | 9.33 | 4.92 | 0.932 | Trained on 60k subsample |
| **M6:** Gradient Boosting (`FA`) | 8.81 | 4.66 | 0.940 | Early stopping |
| **M7:** KNN Regression, $k=15$ (`FA`) | 13.34 | 7.51 | 0.862 | Trained on 40k subsample |
| **M8:** Gradient Boosting, Weather Only (`FW`) | 16.15 | 9.29 | 0.798 | 29 meteorological features |
| **M9: Gradient Boosting, `FA` + Lags (`FB`)** | **6.48** | **3.21** | **0.967** | **Best overall model** |

#### Key Modeling Takeaways & Failure Analysis
1. **Non-Linearity & Memory Matter:** Tree ensembles capture non-linear pollutant interactions, cutting RMSE by ~35% compared to linear baselines (`M6` $8.81$ vs. `M1` $13.60$). Adding historical $\text{PM}_{2.5}$ lags (`M9`) further drops RMSE to **$6.48\ \mu\text{g/m}^3$**.
2. **Weather Alone is Insufficient:** Without co-pollutant channels (`M8`), $R^2$ drops from $0.940$ to $0.798$.
3. **Why `M4` (Log-Target OLS) Failed:** Exponentiating uncalibrated linear predictions on unscaled features magnified small log-scale residuals into massive outliers ($R^2 = -413.1$). Addressing this requires Duan's smearing correction, prediction clipping, or bounded loss functions.
4. **Collinearity in Lasso (`M3`):** High collinearity between $\text{PM}_{10}$ and dust caused unstable coefficient signs ($+31.8$ vs. $-10.2$).

---

### 🌆 Per-City Error Analysis (`M6` Gradient Boosting on 2025)

| City | RMSE ($\mu\text{g/m}^3$) | MAE ($\mu\text{g/m}^3$) | Mean $\text{PM}_{2.5}$ | RMSE / Mean |
| :--- | :---: | :---: | :---: | :---: |
| **Berlin** | 1.29 | 0.94 | 9.66 | 0.13 |
| **Madrid** | 1.53 | 1.06 | 9.90 | 0.15 |
| **Paris** | 1.83 | 1.26 | 11.17 | 0.16 |
| **London** | 1.85 | 1.25 | 9.53 | 0.19 |
| **Athens** | 2.15 | 1.50 | 12.32 | 0.17 |
| **Warsaw** | 3.08 | 1.61 | 22.35 | 0.14 |
| **Cairo** | 4.01 | 2.82 | 23.59 | 0.17 |
| **São Paulo** | 6.83 | 5.27 | 20.76 | 0.33 |
| **Tokyo** | 8.07 | 6.34 | 26.90 | 0.30 |
| **Mexico City** | 8.28 | 6.83 | 28.51 | 0.29 |
| **Beijing** | 18.05 | 13.76 | 83.39 | 0.22 |
| **Delhi** | 19.59 | 13.21 | 80.28 | 0.24 |

- **Permutation Importance (`M6`):** Shuffling $\text{PM}_{10}$ causes a massive $R^2$ drop of **$1.90$**, followed by **dust ($0.22$)**; all other predictors fall below $0.05$.

---

### 🌦️ Unsupervised Weather Regimes (PCA + K-Means)

Applying PCA to 14 weather variables captures **61.8%** of total variance in the first 3 components ($\text{PC1} = 34.7\%$, $\text{PC2} = 14.5\%$) and **81.9%** in 6 components. K-Means ($k=4$) on the top 3 PCs (50,000 training hours) reveals four distinct atmospheric regimes governing pollution accumulation:

| Cluster Regime | Hours | Mean $\text{PM}_{2.5}$ | Median $\text{PM}_{2.5}$ | Temp ($^\circ\text{C}$) | Wind ($\text{km/h}$) | Precip ($\text{mm}$) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **0: Cold, Calm** | 11,281 | **35.09** | 18.9 | 5.8 | 9.4 | 0.01 |
| **1: Mild, Moderate** | 17,932 | **31.68** | 20.8 | 19.3 | 8.0 | 0.05 |
| **2: Warm, Windy** | 11,146 | **20.81** | 14.8 | 26.6 | 12.4 | 0.02 |
| **3: Windy, Wet** | 9,641 | **10.94** | 7.7 | 12.5 | 19.1 | 0.35 |

---

## 🔍 5. Conclusions, Limitations & Future Extensions

### Recommendations
- **Best Accuracy:** Use **Gradient Boosting with lagged $\text{PM}_{2.5}$ (`M9`)** ($\text{RMSE} = 6.48\ \mu\text{g/m}^3$, $R^2 = 0.967$).
- **Interpretability:** Use **Ridge Regression (`M2`)** ($R^2 = 0.858$) when linear coefficients are required, and avoid uncalibrated log-target OLS.

### Limitations
1. **Model-Derived Target:** Open-Meteo air-quality data originates from the **Copernicus CAMS** atmospheric model rather than physical ground monitoring stations; errors partly reflect CAMS chemical parameterization.
2. **Contemporaneous Co-Pollutants:** Same-hour pollutants ($\text{PM}_{10}$, $\text{CO}$, $\text{SO}_2$, dust) are generated alongside $\text{PM}_{2.5}$ by CAMS. True real-time operational forecasting requires strictly lagged inputs.
3. **Sample Scope:** Evaluation spans a single test year (2025) across 12 selected cities, and the `robots.txt` directive must be clarified before public redistribution.

### Future Extensions
- Build a strictly **lagged 1–24h forecasting pipeline** without same-hour chemical predictors.
- Validate against physical ground-sensor networks (e.g., **OpenAQ**).
- Apply **Duan's smearing estimator** or **Tweedie / Quantile loss** to handle target skewness without exponentiation blow-up.
- Incorporate traffic density, industrial emission inventories, public holidays, and hierarchical city-level random effects.

---

## 📚 References

1. Open-Meteo. *Historical Weather API Documentation*. https://open-meteo.com/en/docs/historical-weather-api
2. Open-Meteo. *Air Quality API Documentation*. https://open-meteo.com/en/docs/air-quality-api
3. Open-Meteo. *License (CC BY 4.0) and Terms of Use*. https://open-meteo.com/en/licence
4. Pedregosa et al. *Scikit-learn: Machine Learning in Python*. JMLR 12 (2011), 2825–2830.
5. Hastie, Tibshirani, & Friedman. *The Elements of Statistical Learning*, 2nd ed. Springer (2009).
6. Friedman, J. H. *Greedy Function Approximation: A Gradient Boosting Machine*. Annals of Statistics 29 (2001).
