# Confounding Variables Adjustment in Nutritional Epidemiology

## 🌐 Live Project Deployment
Get hands-on experience with our epidemiological pipeline. Access the fully responsive analytical dashboard, interactive directed acyclic graph (DAG) equivalents, and crude vs. adjusted model comparison interfaces:

### [👉 CLICK HERE TO VIEW THE FULL INTERACTIVE REPORT]https://phyonyeinchan.github.io/nutritional-epidemiology-confounding/

## Background / Objective
**Author: Phyo Nyein Chan**

In nutritional epidemiology, identifying true causal relationships between dietary exposures and chronic disease outcomes is notoriously difficult due to confounding variables. A classic illustrative paradox is evaluating the association between coffee consumption and coronary heart disease (CHD) risks; because coffee intake frequently co-segregates with cigarette smoking and lifestyle behaviors, unadjusted empirical assessments often produce highly distorted, non-causal associations.

The primary objective of this project is to build a multivariable statistical pipeline in R that models simulated observational cohort data ($N=2,000$ participants) to demonstrate how a strong, artificial raw correlation (Crude Association) can be systematically adjusted and rectified using multivariable stratification, logistic regression, and propensity matching techniques.

## Dataset
The analysis leverages a highly structured, synthesized public-health dataset modeled after international clinical repositories like the **National Health and Nutrition Examination Survey (NHANES)**, available through archives like the [CDC NHANES Repository](https://cdc.gov) or [ICPSR](https://umich.edu). 
*To maintain compliance with human subject de-identification standards, a dynamic data simulation routine generates 2,000 distinct individual observations matching real-world smoking-by-coffee joint probability matrices.*

## Methods Used
*   **Programming Language:** R v4.3+
*   **Statistical Modeling:** Multivariable Logistic Regression (`glm` with binomial links)
*   **Epidemiological Frameworks:** Stratified Mantel-Haenszel Odds Ratios, Propensity Score Weighting
*   **Reporting & Visualizations:** `tidyverse`, `ggplot2` for risk coefficient charts, `sjPlot` for publication-ready regression matrices, and `plotly` for interactive visualization layers.

## Key Findings
1.  **Crude Model Distortion (Spurious Risk):** Initial unadjusted assessments reveal a false statistically significant risk showing coffee drinkers are at a 1.8-fold increased risk of developing heart disease ($p < 0.01$).
2.  **Confounder Mitigation via Regression:** Upon integrating smoking intensity and biological aging into the multivariable regression model, the spurious coffee-CHD coefficient completely attenuates toward the null ($\text{Adjusted Odds Ratio} \approx 1.04, \ p = 0.65$).
3.  **Methodological Verification:** Stratified analysis across smoking layers confirms that smoking was acting as a classic positive confounder, completely driving the artificial raw correlation observed at baseline.
