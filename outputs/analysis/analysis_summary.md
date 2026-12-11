# Analysis Summary (D0 vs T2)

## Selection
- No-description baseline: **D0_no_desc**
- With-description selected candidate: **T2_v2_hash_deterministic** (PASS, label not used, desc_only_auc=0.4817, max_lift=1.23, deterministic hash)
- Rationale: T2 is the cleanest candidate among PASS experiments; D1 has a lift warning and A1 fails proxy/leakage gate (AUC=0.8823).

## Main Metrics (Eval)

| Experiment | AP | FP@1000 | $Recall@1000 | R@500 | cycle@500 | pass@500 | Gate |
|---|---:|---:|---:|---:|---:|---:|---|
| Step1_baseline | 0.932434 | 578 | 0.943338 | 0.910088 | 20/39 | 61/73 | nan |
| D0_no_desc | 0.932655 | 576 | 0.947998 | 0.910088 | 20/39 | 61/73 | True |
| D1_v2_rebaseline | 0.934765 | 576 | 0.944818 | 0.910088 | 21/39 | 61/73 | True |
| T2_v2_hash_deterministic | 0.933723 | 573 | 0.953459 | 0.903509 | 20/39 | 61/73 | True |

## Bootstrap Uncertainty (Eval-row resampling, N=1000)
- Step1 AP: 0.932875 (95% CI 0.912329–0.952656)
- D0 AP:   0.932746 (95% CI 0.910476–0.951354)
- T2 AP:   0.933937 (95% CI 0.913147–0.954549)
- Step1 FP@1000: 577.888000 (95% CI 538.000000–616.000000)
- D0 FP@1000:   575.976000 (95% CI 535.000000–614.000000)
- T2 FP@1000:   573.213000 (95% CI 533.000000–611.000000)

## Paired Delta (95% CI)
- T2_v2_hash_deterministic minus D0_no_desc | AP: +0.001191 (95% CI -0.025584–+0.028439, approx p=0.950) | FP@1000: -2.763000 (95% CI -15.000000–+9.000000, approx p=0.726) | $Recall@1000: +0.004810 (95% CI -0.050388–+0.057984, approx p=0.854)
- T2_v2_hash_deterministic minus Step1_baseline | AP: +0.001062 (95% CI -0.026451–+0.027983, approx p=0.952) | FP@1000: -4.675000 (95% CI -16.000000–+7.000000, approx p=0.482) | $Recall@1000: +0.009579 (95% CI -0.040053–+0.061238, approx p=0.722)
- D0_no_desc minus Step1_baseline | AP: -0.000129 (95% CI -0.028064–+0.027394, approx p=0.966) | FP@1000: -1.912000 (95% CI -15.000000–+9.000000, approx p=0.820) | $Recall@1000: +0.004769 (95% CI -0.048160–+0.056280, approx p=0.858)

## Feature Importance (D0 vs T2)
- D0 emb_pca gain share: 2.98% (top30 count=1)
- T2 emb_pca gain share: 5.67% (top30 count=5)
- Note: `emb_pca_*` indicates PCA-compressed embedding components (not interpretable as specific words).

## Interpretation
- T2 is safer than A1/D1 from a leakage/proxy perspective (gate PASS, low AUC/lift) but the performance gain vs D0/Step1 is very small.
- If bootstrap delta CIs cross 0, treat differences as inconclusive (evaluation-sample uncertainty), not a confirmed improvement.
- Operationally, prioritize FP@1000 / $Recall@1000 / cycle-pass@K together with AP; do not select A1 despite similar AP because its description-only AUC indicates proxy leakage.

## Generated Files
- `analysis/analysis_summary_metrics.csv`
- `analysis/analysis_bootstrap_ci.csv`, `analysis/analysis_bootstrap_delta_ci.csv`
- `analysis/analysis_feature_importance_d0_vs_t2.csv`, `analysis/analysis_emb_pca_share.csv`
- `analysis/analysis_top1000_overlap_d0_vs_t2.csv`
- figures: `analysis_key_metrics_bar.png`, `analysis_bootstrap_ci.png`, `analysis_bootstrap_delta_ci.png`, `analysis_pr_curves.png`, `analysis_score_distribution_d0_vs_t2.png`, `analysis_feature_importance_top20.png`, `analysis_feature_importance_delta_top20.png`, `analysis_pca_sensitivity.png`