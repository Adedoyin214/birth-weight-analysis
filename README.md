# Birth Weight Analysis using Frequentist and Bayesian Methods

## 📌 Project Overview
This project analyzes the relationship between **gestational age**, **gender**, and **birthweight** using both
**frequentist (linear regression)** and **Bayesian inference** techniques.

The aim is to identify the key drivers of birthweight while demonstrating how Bayesian simulation complements
classical statistical methods in terms of robustness, uncertainty quantification, and decision-making.

This repository is designed as a **data science portfolio project**, showcasing analytical thinking,
statistical modeling, and clear communication of insights.

---

## 🎯 Problem Statement
Birthweight is a critical indicator of neonatal health. Understanding which factors significantly influence
Birthweight can inform healthcare planning and policy decisions.

This project addresses the following questions:
- Does gestational age significantly affect birthweight?
- Does gender have a meaningful impact after controlling for gestational age?
- Are Bayesian and frequentist results consistent?

---

## 🧠 Methodology

### 1. Frequentist Analysis
- Ordinary Least Squares (OLS) linear regression
- Hypothesis testing using p-values and standard errors

### 2. Bayesian Analysis
- Bayesian linear regression
- Uniform priors
- 10,000 posterior simulations
- Posterior means, standard deviations, and credible intervals

### 3. Predictive Inference
- Posterior predictive simulations
- Comparison between:
  - **Credible intervals** (uncertainty in the mean)
  - **Prediction intervals** (individual-level uncertainty)

---

## 📊 Key Results

### Regression Results (OLS)
- **Gestational age** has a strong and statistically significant positive effect on birthweight  
  → ~103 grams increase per additional week (p < 0.01)
- **Gender** is not statistically significant

### Bayesian Results
- Posterior means closely match OLS estimates
- Strong agreement confirms model stability and robustness

### Uncertainty Analysis
- Expected birthweight increases with gestational age
- Prediction intervals are wider than credible intervals, reflecting real-world variability

---

## 🔍 Key Insights
- Gestational age is the **dominant determinant** of birthweight
- Gender adds limited predictive value in this model
- Bayesian methods enhance interpretability and uncertainty analysis
- Combining inferential frameworks strengthens confidence in conclusions

---

## 🛠 Tools & Technologies
- Python / R
- Jupyter Notebook
- Linear Regression
- Bayesian Simulation
- Statistical Inference
- Data Visualization

---

## 📁 Repository Structure
