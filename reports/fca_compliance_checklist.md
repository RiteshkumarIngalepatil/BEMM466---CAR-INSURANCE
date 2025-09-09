# FCA Compliance Checklist (Skeleton)

## 1. Data & Lineage
- [ ] Data register: sources, dates, fields (add `reports/data_register.md`)
- [x] Raw files: `merged_df.csv`, `hholdswcarsdisposable202021final.xls`
- [x] Clean artifact: `data/clean/train_base.parquet`

## 2. Reproducibility
- [x] Scripts 01->14 produce all artifacts deterministically
- [ ] Requirements/environment file checked in

## 3. Model Governance
- [x] Model selection with CV; calibration
- [x] Thresholds chosen via cost and recall constraints (`models/thresholds.json`)
- [ ] Monitoring plan (PSI/KS drift: `reports/drift_metrics.csv`)

## 4. Explainability
- [x] Permutation importance (`reports/perm_importance.csv`)
- [x] PDP plots (`reports/figures/pdp_*.png`)
- [x] Calibration curve (`reports/figures/calibration_curve.png`)

## 5. Fairness
- [x] Subgroup metrics (`reports/fairness_metrics.csv`)
- [ ] Review disparities and mitigations

## 6. Pricing & Affordability
- [x] Premium sensitivity (`reports/premium_sensitivity.csv`)
- [x] Affordability vs ONS (`reports/affordability_by_decile.csv`)
- [x] Progressivity metrics (`reports/affordability_indices.json`)

## 7. Documentation
- [x] Executive summary (`reports/executive_summary.md`)
- [ ] Technical appendix with data/feature details
