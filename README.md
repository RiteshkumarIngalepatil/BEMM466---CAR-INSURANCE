##  Project Purpose
This repository contains the implementation code for a research project on *fairness, transparency, and affordability in UK motor insurance pricing*.  
The Jupyter notebook (CAR_INSURANCE_CODES.ipynb) builds a pipeline that transforms accident and socio-economic data into an *interpretable risk score (300–850)*.  

The framework maps accident probabilities into premiums and evaluates models using *accuracy, fairness, affordability, and robustness tests*.  
This repository complements the written report REPORT_CAR_INSURANCE_2025.docx.

---

##  Dataset Overview
The project integrates three authoritative UK datasets:

1. *Department for Transport (DfT, 2023) – Road Accident Statistics*  
   - Tables: collision, vehicle, casualty.  
   - Features: driver demographics, vehicle type, road type, speed limit, weather, lighting, time of day.  
   - Target: binary accident severity (slight = 0, serious/fatal = 1).  

2. *Financial Conduct Authority (FCA, 2023) – Claim Severity Benchmarks*  
   - Provides average claim costs by accident type.  
   - Used to translate probabilities into expected losses and premiums.  

3. *Office for National Statistics (ONS, 2023) – Household Income Deciles*  
   - Provides disposable income distributions.  
   - Used to test affordability by comparing premiums with household income.  

---

##  Methods Implemented

### 1. Data Preparation
- Merged DfT collision, vehicle, and casualty tables.  
- Removed post-outcome variables to prevent leakage.  
- Applied *SMOTE* oversampling for class balance (Chawla et al., 2002).  
- One-hot encoded categorical variables.  
- Winsorised continuous variables (driver age, vehicle age) at 1st and 99th percentiles.  

### 2. Model Training
Three models were compared:
- *Logistic Regression (LR)* – interpretable baseline (Hosmer et al., 2013).  
- *Random Forest (RF)* – non-linear interactions (Breiman, 2001).  
- *XGBoost (XGB)* – advanced gradient boosting (Chen & Guestrin, 2016).  

Imbalance handled using:
- Class weights (LR).  
- Balanced sampling (RF).  
- scale_pos_weight and regularisation (XGB).  

### 3. Model Validation
- *ROC-AUC* and *PR-AUC* for discrimination (King & Zeng, 2001; Davis & Goadrich, 2006).  
- *Brier Score* and calibration plots for probability alignment (Brier, 1950).  
- Confusion matrices at policy thresholds to assess false negatives vs false positives.  
- Bootstrap confidence intervals (1,000 reps) for statistical reliability.  

### 4. Risk Score Construction
- Probabilities transformed into a *300–850 risk score* (Antonio & Valdez, 2010).  
- Risk scores mapped to *premiums* using FCA severity benchmarks.  
- Premium redistribution tables highlight reduced cross-subsidisation.  

### 5. Interpretability
- *SHAP values* for global and local feature importance (Lundberg & Lee, 2017).  
- *Partial Dependence Plots (PDPs)* for marginal effects.  

### 6. Fairness and Affordability
- Subgroup analysis by *age, gender, deprivation, and geography*.  
- Recalibration reduced overprediction for young, old, and deprived groups (Cowgill & Tucker, 2019; Xin & Huang, 2024).  
- Premium-to-income ratios and *concentration indices* tested affordability (Wagstaff & van Doorslaer, 2000).  

### 7. Stress Testing
- Perturbation of key features (pedestrian involvement, speed limits, casualty counts).  
- Economic shock: +25% inflation applied to FCA severity benchmarks.  
- Results confirmed proportional premium structure stability, though affordability pressures increased in high-risk bands.  

---

## Outputs Generated
The notebook produces:
- *Performance metrics*: ROC-AUC, PR-AUC, Brier Score, calibration error.  
- *Calibration plots* and *confusion matrices*.  
- *SHAP plots* (global summary and local examples).  
- *Premium redistribution tables* by risk band.  
- *Affordability curves* across ONS income deciles.  
- *Stress test charts* showing sensitivity to shocks.  

---

##  Desired Outcomes
The goals of this project are to:
- Create a *transparent, auditable pipeline* from raw data → probability → risk score → premium.  
- Balance *predictive performance* with *interpretability, fairness, and affordability*.  
- Provide a *reproducible framework* for insurers, regulators, and policymakers.  
- Highlight trade-offs between *actuarial soundness* and *social equity* in compulsory motor insurance.  

---

##  How to Run
1. Clone this repository and open CAR_INSURANCE_CODES.ipynb.  
2. Place raw datasets in data/raw/ (DfT accidents, FCA claims, ONS income).  
3. Install dependencies:  
   ```bash
   pip install scikit-learn xgboost imbalanced-learn shap matplotlib pandas
