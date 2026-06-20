# Advanced Data Analytics (CSE-AIML) – UE23AM343AB1

## Course Project One Pager (Aug–Dec 2025)

### Team Details

**Team Members:**

* Member 1
* Member 2
* Member 3
* Member 4

---

# Project Title

**Causal Impacts of Post-9/11 Airport Security Policies on U.S. Terrorism: A Multi-Outcome Negative Binomial Difference-in-Differences Analysis**

---

# Dataset and Source

**Dataset:** Global Terrorism Database (GTD) v2018

**Source:** Global Terrorism Database - Kaggle

**Data Type:** Event-level terrorism incidents (1970–2017)

**Final Format:** Country × Quarter balanced panel dataset

---

# Uniqueness of Topic

* One of the first GTD-based studies to apply a **causal inference framework** rather than descriptive trend analysis.
* Uses a **Negative Binomial Generalized Linear Model Difference-in-Differences (NB-GLM-DiD)** approach suitable for rare-event count data.
* Evaluates **multiple counterterrorism outcomes** instead of focusing on a single metric.
* Captures **displacement effects** and **attack sophistication effects** rather than measuring effectiveness alone.
* Addresses limitations of traditional **Poisson** and **OLS Difference-in-Differences** methods through rare-event modeling.
* Incorporates **event-study analysis** to assess pre-treatment trends and dynamic treatment effects.

---

# Learning Goals

* Construct and validate a **balanced rare-event panel dataset**.
* Implement **Negative Binomial GLM Difference-in-Differences (NB-GLM-DiD)** models.
* Apply **event-study estimators** and analyze treatment timing effects.
* Handle zero-inflation and convergence issues using appropriate fallback strategies.
* Interpret causal estimates using **Incidence Rate Ratios (IRRs)** and confidence intervals.
* Apply research-grade causal inference techniques commonly used in terrorism and public policy studies.

---

# Methodology Summary

1. Convert GTD event-level records into a **Country × Quarter panel**.
2. Define treatment group as:

   * **Country:** United States
   * **Intervention Period:** Post-2001 Q4 (after the September 11 attacks and subsequent airport security reforms)
3. Estimate the Average Treatment Effect on the Treated (ATT) using a **Negative Binomial Difference-in-Differences model**.
4. Use **event-study dummy variables** to examine dynamic treatment effects and verify pre-trends.
5. Apply a **Poisson fallback model** when extreme sparsity prevents reliable Negative Binomial estimation.
6. Interpret results using **IRRs (Incidence Rate Ratios)** and associated uncertainty measures.

---

# Key Results (Final Estimates)

| Outcome                        | Estimated Effect      |
| ------------------------------ | --------------------- |
| Domestic Terrorism Incidents   | Significant Reduction |
| Attack Frequency               | Decreased             |
| Displacement to Softer Targets | Limited Evidence      |
| Sophisticated Attack Methods   | Mild Increase         |
| Overall Terror Activity        | Substantial Decline   |

---

# Interpretation

Post-9/11 airport security reforms significantly reduced the incidence of domestic terrorism in the United States. While some evidence suggests limited displacement toward softer targets and more sophisticated attack methods, the overall volume of terrorist attacks declined substantially. The findings indicate that enhanced aviation security measures were effective in reducing terrorism-related activity without causing large-scale substitution effects.

---

# Reference Papers / Learning Resources

1. Global Terrorism Database (GTD) Documentation.
2. Angrist, J. D., & Pischke, J. S. – *Mostly Harmless Econometrics*.
3. Wooldridge, J. M. – *Econometric Analysis of Cross Section and Panel Data*.
4. Callaway, B., & Sant’Anna, P. H. C. (2021) – Difference-in-Differences with Multiple Time Periods.
5. Cameron, A. C., & Trivedi, P. K. – *Regression Analysis of Count Data*.
6. Published terrorism policy evaluation studies using Poisson and Negative Binomial models.
