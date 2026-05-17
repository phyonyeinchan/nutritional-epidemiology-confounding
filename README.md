# Confounding Variables Adjustment in Nutritional Epidemiology

## 🌐 Live Project Deployment
Get hands-on experience with our advanced causal inference and nutritional analytics pipeline. Access the fully responsive analytical dashboard, interactive directed acyclic graph (DAG) models, propensity score matching configurations, and machine learning diagnostic discrimination layers:

### [👉 CLICK HERE TO VIEW THE FULL INTERACTIVE REPORT](https://phyonyeinchan.github.io/nutritional-epidemiology-confounding/)

---

## 📌 Background & Research Objective
**Author: Phyo Nyein Chan**

In nutritional epidemiology and observational medicine, identifying genuine causal relationships between dietary exposures and chronic disease outcomes is deeply challenging due to the ubiquitous presence of confounding variables. A classic illustrative paradox is evaluating the direct risk association between coffee consumption and coronary heart disease (CHD) outcomes. Because coffee intake frequently co-segregates with cigarette smoking, physical inactivity, and distinct age demographics, raw empirical assessments often produce highly distorted, non-causal risk correlations.

The primary objective of this project is to construct an advanced multivariable causal inference pipeline in R that models simulated large-scale observational cohort data ($N=2,000$ participants) to demonstrate how a strong, spurious raw risk (Crude Association) can be systematically unmasked, controlled, and rectified. 

By applying structural causal frameworks, propensity-based data matching, diagnostic validation tests, and machine learning predictors, this repository bridges the gap between traditional associative statistics and true structural causal modeling.

---

## 📊 Dataset Structure
The analytical architecture leverages a high-fidelity synthetic public-health dataset specifically modeled after international cross-sectional and longitudinal tracking databases like the **National Health and Nutrition Examination Survey (NHANES)**, which are archived via public nodes such as the [CDC NHANES Data Repository](https://cdc.gov) or [ICPSR](https://umich.edu).

To preserve strict participant anonymity in compliance with institutional human-subject sharing guidelines while ensuring absolute, 100% computational reproducibility, a dynamic data simulation layer compiles 2,000 unique individual profiles. The underlying data generation module explicitly programs joint exposure-by-confounder probability matrices where coffee usage is heavily driven by smoking behaviors, and CHD is strictly independent of coffee when conditioning on smoking and age (True Independent Effect Size = 0.00).

---

## 🛠️ Methods & Technological Stack
*   **Core Computing Environment:** R Programming Language (v4.3+)
*   **Data Wrangling & Reshaping Ecosystem:** `tidyverse`, `dplyr`, `tidyr`
*   **A Priori Causal Identification:** `dagitty` and `ggdag` for causal graph building and backdoor pathway visualization.
*   **Multivariable Statistical Modeling:** Logistic Regression via Generalized Linear Models (`glm` with binomial links).
*   **Machine Learning Data Balancing:** `MatchIt` for non-parametric Propensity Score Matching (PSM).
*   **Model Calibration & Diagnostic Tools:** `car` for Multicollinearity assessment, `ResourceSelection` for Hosmer-Lemeshow testing.
*   **Supervised ML & Predictive Analytics:** `caret` for 10-fold cross-validated probability classifications, and `pROC` for structural performance testing.
*   **Interactive Visualizations:** Publication-ready tables using `sjPlot`, unified static grids via `ggplot2`, and responsive visual dashboards via `plotly`.

---

## 🔬 Core Methodological Steps

### 1. Simple Unadjusted Evaluation (Crude Model)
Fits an unadjusted baseline logistic model to quantify the raw associative strength between coffee drinking and cardiac endpoints, replicating historical analytical errors that led to false-positive cardiovascular health alerts.

### 2. A Priori Backdoor Path Formulation (DAGs)
Maps explicit structural causal assumptions without relying on pure p-value choices, confirming that smoking satisfies the backdoor criterion and must be blocked to prevent residual confounding.

### 3. Non-Parametric Machine Learning Balancing (PSM)
Executes a 1:1 nearest neighbor propensity matching model based on logistic distance fields, restructuring the observational dataset into a highly balanced cohort that mimics a randomized controlled trial (RCT).

### 4. Multivariable Logistic Adjustments
Runs a side-by-side multivariable regression model evaluating coffee exposure while concurrently adjusting for continuous age trends and categorical smoking profiles.

### 5. Rigorous Statistical Verification & Sensitivity Tests
*   **Variance Inflation Factors (VIF):** Screens for collinear relationships between our adjusting control factors (Age and Smoking).
*   **Hosmer-Lemeshow Test:** Evaluates predictive model calibration across 10 distinct mathematical bins.
*   **E-Value Sensitivity Framework:** Quantifies the precise threshold boundary required for any unmeasured or unobserved confounder to fully explain away the observed crude risk association.

### 6. Classification Discrimination Analysis (ROC-AUC)
Splits the data into independent training ($80\%$) and testing ($20\%$) subsets to cross-validate and contrast the classification accuracy of the crude unadjusted structure against the fully adjusted machine learning framework.

---

## 📈 Key Clinical & Analytics Findings
1.  **Spurious Crude Association:** Initial unadjusted modeling yields a false, statistically significant positive hazard, showing coffee drinkers have an Odds Ratio ($\text{OR} \approx 1.76$, $p < 0.001$). This incorrectly implies that coffee spikes heart disease risk by $76\%$.
2.  **Complete Attenuation Post-Adjustment:** Once smoking intensity and age variables are added to the multivariable regression model, the spurious coffee coefficient completely disappears and drops to the null ($\text{Adjusted Odds Ratio} \approx 1.04, \ p = 0.74$). Concurrently, smoking remains a powerful independent clinical risk factor ($\text{OR} \approx 3.63, \ p < 0.001$).
3.  **Algorithmic and Diagnostic Validation:** Propensity matching aligns baseline characteristics smoothly, dropping the absolute Standardized Mean Difference (SMD) for all confounders below the $0.1$ threshold boundary. The post-match analysis confirms zero real hazard ($\text{Matched OR} \approx 1.03, \ p = 0.81$). Furthermore, the machine learning discrimination analysis shows a massive improvement in classification accuracy, where the Adjusted ML Model achieves an AUC score of $0.82$, completely outperforming the Crude Model's weak score of $0.53$.
