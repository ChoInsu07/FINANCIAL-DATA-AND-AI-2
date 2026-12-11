# Step2 Dev2 결과 분석 보고서 (PCA 검증 + Description 실험 + 통계 분석)

## 1) 요약 (Executive Summary)
- PCA는 기존 MiniLM 임베딩 캐시(v1/v2/v3)만 사용해 재검증했고, 사전 기준(성능 우선 + 효율 tie-break)으로 **`PCA_N=16`**을 선정했다.
- 설명문 실험은 라벨 미사용(`label_used_in_generation=false`) 조건에서 D0/D1/T1/T2/R1/A1을 비교했다.
- **선정 후보(T2, 설명문 있음)**는 게이트를 통과(`desc_only_auc=0.4817`, `max_lift=1.23`)했고, **D0(설명문 없음)** 대비 AP/FP@1000/$Recall@1000가 소폭 개선처럼 보였지만 bootstrap 95% CI가 0을 가로질러 **통계적으로 확정된 개선으로 단정할 수 없다**.
- **A1(amount 시나리오)**은 AP가 일부 실험보다 높아 보였지만 `desc_only_auc=0.8823`으로 게이트 FAIL(프록시/누수 신호)이라 **채택 제외**.
- 결론: 현재 결과만으로는 “설명문 추가가 성능을 유의미하게 개선했다”고 말하기 어렵고, T2는 **안전한 후보(성능 우위 확정 아님)**로 기록하는 것이 적절하다.

---

## 2) 실험 범위 / 공정성 조건
- 데이터/스플릿: `part2_embedding_dev2/baseline/features_model1.csv.gz` 기준, 기존 `is_train` split 고정.
- PCA: 기존 임베딩 캐시(`existing_results_part2_embedding/v1_v2_v3`)만 사용, **PCA fit은 Train(`is_train==1`)만** 사용.
- 모델/지표: LightGBM 동일 설정(기존 Step2와 동일), 동일 지표(`AP`, `FP@K`, `$Recall@K`, `R@K`, `cycle/pass@K`).
- 라벨 안전 규칙: description 생성 시 `y/is_laundering/pattern` 미사용. (X1은 진단용으로만 계획됐고 본 실행 산출물 없음)
- 분석 노트북: `Part2_analysis_T2_vs_D0.ipynb` 실행 완료(재학습은 LGBM만, 임베딩 재생성 없음).

**Table A. Artifact / Run Status (English)**

| Item | Status | Path / Note |
|---|---|---|
| PCA validation outputs | DONE | `outputs/pca_sensitivity/` |
| Completed experiments | DONE | `D0_no_desc`, `D1_v2_rebaseline`, `T1_type_deterministic`, `T2_v2_hash_deterministic`, `A1_amount_scenario`, `R1_fact_context` |
| Not executed | NOT DONE | `D2_neutral_fixed`, `A2_type_amount_scenario`, `X1_label_leak_diagnostic` |
| Compare table (latest) | DONE | `outputs/desc_experiment_compare.csv` |
| Statistical analysis outputs | DONE | `outputs/analysis/` (CSV/PNG/MD) |

---

## 3) PCA 검증 결과 (MiniLM 캐시 재사용)
### 3-1. v2 기준 민감도 (선정 근거)
- v2(`v2_desc_type_weak`) 캐시 기준으로 `PCA_N=16`이 AP 최고였고, `FP@1000`도 가장 낮았다.
- 선정 규칙: Step1 대비 악화 없는 후보 중 AP 최대, tie 시 FP@1000/$Recall@1000/차원수 고려.

**Table 1. PCA Sensitivity (v2, MiniLM cache, Train-fit only, English)**

| PCA_N | Fit_Rows | EVR_Sum | AP | FP@1000 | $Recall@1000 | R@500 | cycle@500 | pass@500 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 8 | 97719 | 0.733777 | 0.932828 | 573 | 0.956444 | 0.907895 | 19/39 | 61/73 |
| 16 | 97719 | 0.881134 | 0.935568 | 572 | 0.957187 | 0.910088 | 20/39 | 61/73 |
| 32 | 97719 | 0.967501 | 0.932336 | 576 | 0.946961 | 0.910088 | 21/39 | 61/73 |
| 64 | 97719 | 0.992708 | 0.934911 | 574 | 0.951225 | 0.912281 | 21/39 | 61/73 |
| 128 | 97719 | 0.998516 | 0.933692 | 573 | 0.953108 | 0.907895 | 20/39 | 61/73 |

- Source: `outputs/pca_sensitivity/pca_sensitivity_v2_minilm.csv`, `outputs/pca_sensitivity/pca_selected.json`

### 3-2. v1/v2/v3 안정성 확인 (AP)
- 16에서 v2가 v1/v3보다 높았지만, 모든 PCA_N에서 v2가 항상 우세한 것은 아니었다(완전 안정은 아님).
- 따라서 “16이 항상 최적”이 아니라 “현재 캐시/기준에서 가장 합리적인 선택”으로 해석.

**Table 2. PCA Stability Across v1/v2/v3 (AP, English)**

| PCA_N | v1_AP | v2_AP | v3_AP | v2_ge_v1 | v2_ge_v3 |
|---:|---:|---:|---:|---:|---:|
| 8 | 0.932855 | 0.932828 | 0.932121 | False | True |
| 16 | 0.931954 | 0.935568 | 0.935429 | True | True |
| 32 | 0.932068 | 0.932336 | 0.932634 | True | False |
| 64 | 0.933867 | 0.934911 | 0.934825 | True | True |
| 128 | 0.935373 | 0.933692 | 0.932057 | False | True |

- Source: `outputs/pca_sensitivity/pca_selected.json`
- Figure: ![PCA Sensitivity](outputs/analysis/analysis_pca_sensitivity.png)
  - 해석: EVR은 PCA 차원 증가에 따라 증가하지만, AP는 단조 증가하지 않음. 본 실험에서는 16이 성능/효율 균형점.

---

## 4) 전체 실험 결과 (Gate + Performance)
### 4-1. 안전성/게이트 요약
- D0/D1/T1/T2/R1은 gate PASS.
- D1/T1은 `max_lift_y1_over_y0 > 1.3` 경고가 있어 해석 주의.
- A1은 `desc_only_auc=0.8823`으로 **게이트 FAIL** (라벨 미사용이어도 amount proxy가 강하게 작동).

**Table 3. Experiment Safety/Gate Summary (English)**

| Experiment | Label_Used | Gate_Pass | desc_only_auc | max_lift | pca_n | Decision | Note |
|---|---:|---:|---:|---:|---:|---|---|
| D0_no_desc | False | True | N/A | 1.000000 | 16 | candidate | constant description (AUC not applicable) |
| D1_v2_rebaseline | False | True | 0.495905 | 1.457304 | 16 | candidate | lift warning (>1.3) |
| T1_type_deterministic | False | True | 0.440813 | 1.568701 | 16 | candidate | lift warning (>1.3) |
| T2_v2_hash_deterministic | False | True | 0.481688 | 1.230548 | 16 | candidate | clean PASS (selected) |
| R1_fact_context | False | True | N/A | 1.000000 | 16 | candidate | constant description (AUC not applicable) |
| A1_amount_scenario | False | False | 0.882297 | 9.610132 | 16 | fail_gate_not_selectable | proxy/leakage signal |

- Source: `outputs/desc_experiment_compare.csv`, 각 `outputs/*/validation.json`

### 4-2. 성능 비교 (전체 완료 실험)
**Table 4. Main Performance Comparison (All Completed, English)**

| Experiment | Gate | desc_only_auc | AP | dAP_vs_Step1 | dAP_vs_D1 | FP@1000 | $Recall@1000 | R@500 | cycle@500 | pass@500 | Decision |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| D1_v2_rebaseline | PASS | 0.495905 | 0.934765 | +0.000931 | +0.000000 | 576 | 0.944818 | 0.910088 | 21/39 | 61/73 | candidate |
| T2_v2_hash_deterministic | PASS | 0.481688 | 0.933723 | -0.000111 | -0.001043 | 573 | 0.953459 | 0.903509 | 20/39 | 61/73 | candidate |
| T1_type_deterministic | PASS | 0.440813 | 0.933075 | -0.000759 | -0.001691 | 577 | 0.945302 | 0.912281 | 20/39 | 61/73 | candidate |
| D0_no_desc | PASS | N/A | 0.932655 | -0.001179 | -0.002110 | 576 | 0.947998 | 0.910088 | 20/39 | 61/73 | candidate |
| R1_fact_context | PASS | N/A | 0.931030 | -0.002804 | -0.003736 | 573 | 0.955522 | 0.901316 | 19/39 | 61/73 | candidate |
| A1_amount_scenario | FAIL | 0.882297 | 0.933581 | -0.000253 | -0.001185 | 576 | 0.946601 | 0.907895 | 19/39 | 61/73 | fail_gate_not_selectable |

- Source: `outputs/desc_experiment_compare.csv`
- 해석:
  - D1이 AP는 가장 높지만 lift 경고가 있고 FP@1000/$Recall@1000이 Step1보다 나쁨.
  - T2는 AP 최고는 아니지만 게이트가 깨끗하고 운영지표 균형이 비교적 좋음.
  - A1은 성능보다 안전성(프록시) 실패가 우선이라 제외.

---

## 5) 핵심 비교: D0 (No Description) vs T2 (With Description)
### 5-1. 선정 이유
- **D0_no_desc**: 설명문 슬롯 제거(ablation) → 설명문 효과의 기준선
- **T2_v2_hash_deterministic**: 유형쌍 기반 결정론적 목적 문장(라벨 미사용, PASS, 재현성 좋음) → 설명문 있음 후보 중 가장 안전
- **참고**: Step1(기준), D1(최고 AP지만 lift 경고)

### 5-2. 동일 재학습 기준 성능 비교 (분석 노트북 결과)
- 아래 표는 `analysis_summary_metrics.csv` 기준(동일 프로토콜로 재학습/평가하여 점수·CI 계산).
- 참고: Step1은 본 분석 재학습에서 AP `0.932434`로 계산되어, 기존 기록(`0.933834`)과 소폭 차이가 있음. 따라서 **본 섹션은 analysis 산출물 내부 값끼리 비교**한다.

**Table 5. Focused Metrics (Re-trained Analysis Run, English)**

| Experiment | Gate | desc_only_auc | max_lift | AP | dAP_vs_Step1 | dAP_vs_D0 | FP@1000 | $Recall@1000 | R@500 | R@1000 | cycle@500 | pass@500 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Step1_baseline | N/A | N/A | N/A | 0.932434 | +0.000000 | -0.000221 | 578 | 0.943338 | 0.910088 | 0.925439 | 20/39 | 61/73 |
| D0_no_desc | PASS | N/A | 1.000000 | 0.932655 | +0.000221 | +0.000000 | 576 | 0.947998 | 0.910088 | 0.929825 | 20/39 | 61/73 |
| T2_v2_hash_deterministic | PASS | 0.481688 | 1.230548 | 0.933723 | +0.001288 | +0.001067 | 573 | 0.953459 | 0.903509 | 0.936404 | 20/39 | 61/73 |
| D1_v2_rebaseline (ref) | PASS | 0.495905 | 1.457304 | 0.934765 | +0.002331 | +0.002110 | 576 | 0.944818 | 0.910088 | 0.929825 | 21/39 | 61/73 |

- Source: `outputs/analysis/analysis_summary_metrics.csv`

### 5-3. 통계적 불확실성 (Bootstrap 95% CI)
- 방법: eval row resampling bootstrap (`N_BOOT=1000`), paired delta는 동일 resample 사용.
- 해석 주의: **평가 샘플 불확실성**을 본 것이며, 학습 랜덤성(멀티시드) 전체를 의미하지는 않음.

**Table 6. Bootstrap 95% CI (Key Metrics, English)**

| Experiment | Metric | Mean | CI95_Low | CI95_High |
|---|---|---:|---:|---:|
| Step1_baseline | AP | 0.932875 | 0.912329 | 0.952656 |
| D0_no_desc | AP | 0.932746 | 0.910476 | 0.951354 |
| T2_v2_hash_deterministic | AP | 0.933937 | 0.913147 | 0.954549 |
| Step1_baseline | FP@1000 | 577.888 | 538.000 | 616.000 |
| D0_no_desc | FP@1000 | 575.976 | 535.000 | 614.000 |
| T2_v2_hash_deterministic | FP@1000 | 573.213 | 533.000 | 611.000 |
| Step1_baseline | $Recall@1000 | 0.943966 | 0.855406 | 1.037525 |
| D0_no_desc | $Recall@1000 | 0.948735 | 0.851541 | 1.040409 |
| T2_v2_hash_deterministic | $Recall@1000 | 0.953545 | 0.860454 | 1.052806 |
| Step1_baseline | R@1000 | 0.925684 | 0.842105 | 1.013158 |
| D0_no_desc | R@1000 | 0.929877 | 0.846491 | 1.019737 |
| T2_v2_hash_deterministic | R@1000 | 0.935936 | 0.853070 | 1.024123 |

- Source: `outputs/analysis/analysis_bootstrap_ci.csv`

**Table 7. Paired Delta 95% CI (English)**

| Comparison | Metric | Delta_Mean | CI95_Low | CI95_High | Approx_p_two_sided |
|---|---|---:|---:|---:|---:|
| T2_v2_hash_deterministic minus D0_no_desc | AP | +0.001191 | -0.025584 | +0.028439 | 0.950 |
| T2_v2_hash_deterministic minus D0_no_desc | FP@1000 | -2.763000 | -15.000000 | +9.000000 | 0.726 |
| T2_v2_hash_deterministic minus D0_no_desc | $Recall@1000 | +0.004810 | -0.050388 | +0.057984 | 0.854 |
| T2_v2_hash_deterministic minus D0_no_desc | R@1000 | +0.006059 | -0.019737 | +0.032895 | 0.726 |
| T2_v2_hash_deterministic minus Step1_baseline | AP | +0.001062 | -0.026451 | +0.027983 | 0.952 |
| T2_v2_hash_deterministic minus Step1_baseline | FP@1000 | -4.675000 | -16.000000 | +7.000000 | 0.482 |
| T2_v2_hash_deterministic minus Step1_baseline | $Recall@1000 | +0.009579 | -0.040053 | +0.061238 | 0.722 |
| D0_no_desc minus Step1_baseline | AP | -0.000129 | -0.028064 | +0.027394 | 0.966 |
| D0_no_desc minus Step1_baseline | FP@1000 | -1.912000 | -15.000000 | +9.000000 | 0.820 |
| D0_no_desc minus Step1_baseline | $Recall@1000 | +0.004769 | -0.048160 | +0.056280 | 0.858 |

- Source: `outputs/analysis/analysis_bootstrap_delta_ci.csv`
- 해석: T2-D0, T2-Step1, D0-Step1 모두 핵심 지표 delta CI가 0을 포함한다. 즉, 관측된 차이는 **작고 불확실**하다.

### 5-4. Top-1000 경보 목록 변화 (운영 관점)
**Table 8. Top-1000 Overlap (D0 vs T2, English)**

| Group | Count | TP | FP | Sum_Amount_TP |
|---|---:|---:|---:|---:|
| only_d0 | 206 | 4 | 202 | 22784000.0 |
| only_t2 | 206 | 7 | 199 | 37732500.0 |
| intersection | 794 | 420 | 374 | 2572303900.0 |

- Source: `outputs/analysis/analysis_top1000_overlap_d0_vs_t2.csv`
- 해석: Top-1000 중 794건은 동일하지만 206건은 서로 다르다. T2가 only 구간에서 TP를 조금 더 잡았으나(7 vs 4), 규모가 작아 전체 성능을 확정적으로 바꿨다고 보긴 어렵다.

### 5-5. 시각화 (D0 vs T2)
- ![Key Metrics](outputs/analysis/analysis_key_metrics_bar.png)
  - 목적: AP/FP@1000/$Recall@1000 핵심 지표를 한눈에 비교.
- ![Bootstrap CI](outputs/analysis/analysis_bootstrap_ci.png)
  - 목적: 지표별 평균과 95% CI 확인(중첩 여부).
- ![Paired Delta CI](outputs/analysis/analysis_bootstrap_delta_ci.png)
  - 목적: D0/T2/Step1 간 차이(delta)의 CI가 0을 포함하는지 확인.
- ![PR Curves](outputs/analysis/analysis_pr_curves.png)
  - 목적: AP 차이가 특정 구간인지 전반적인지 확인.
- ![Score Distribution](outputs/analysis/analysis_score_distribution_d0_vs_t2.png)
  - 목적: 클래스별 score 분포 변화(분리/겹침) 확인.

---

## 6) 피처 중요도 변화 (설명문 유무 효과)
### 6-1. 임베딩(PCA) 성분 사용량 변화
- 설명문이 있는 T2에서 `emb_pca_*` 중요도 비중이 D0보다 증가했다.
- 단, `emb_pca_*`는 PCA 압축 성분이므로 **어떤 단어/문구가 중요한지는 해석 불가**.

**Table 9. Embedding PCA Feature Share (English)**

| Experiment | emb_pca_feature_count | emb_pca_gain_sum | total_gain_sum | emb_pca_gain_share_pct | emb_pca_in_top30 | emb_pca_gain_share_top30_pct |
|---|---:|---:|---:|---:|---:|---:|
| D0_no_desc | 16 | 4417.45 | 148438.81 | 2.98 | 1 | 1.15 |
| T2_v2_hash_deterministic | 16 | 8427.72 | 148576.62 | 5.67 | 5 | 2.39 |

- Source: `outputs/analysis/analysis_emb_pca_share.csv`

### 6-2. 중요도 상위 피처/변화 (요약)
- 공통적으로 `dst_band_in_cnt_2d/12h`, `src_in_amt_1d/30m`, `amount`, `amt_to_last_in` 등 기존 거래 피처가 상위권을 유지.
- T2에서는 `emb_pca_0`이 상위권(Top10 근처)으로 올라오고, 일부 `emb_pca_*`의 gain이 증가.
- 동시에 비embedding 피처 일부도 증감이 있어, “설명문 추가 = 임베딩만 단순 증가”로 해석하면 과함.

**Table 10. Feature Importance Snapshot (D0 vs T2, English)**

| Feature | gain_d0 | gain_t2 | delta_gain_t2_minus_d0 | rank_d0 | rank_t2 | is_emb_pca |
|---|---:|---:|---:|---:|---:|---:|
| dst_band_in_cnt_2d | 46950.71 | 46863.62 | -87.09 | 1 | 1 | False |
| dst_band_in_cnt_12h | 21597.94 | 22104.35 | +506.41 | 2 | 2 | False |
| src_in_amt_1d | 13707.04 | 13488.98 | -218.06 | 3 | 3 | False |
| amount | 6239.64 | 6355.69 | +116.04 | 6 | 6 | False |
| emb_pca_0 | 647.95 | 1591.15 | +943.21 | 16 | 11 | True |
| dst_band_in_amt_1d | 1017.15 | 56.44 | -960.71 | 11 | 55 | False |

- Source: `outputs/analysis/analysis_feature_importance_d0_vs_t2.csv`
- Figure: ![Top20 Feature Importance](outputs/analysis/analysis_feature_importance_top20.png)
- Figure: ![Gain Delta Top20](outputs/analysis/analysis_feature_importance_delta_top20.png)
  - 목적: 설명문 유무에 따른 중요 피처 순위/기여도 변화 시각화.

---

## 7) 해석 및 한계
- **해석 (보수적):** T2는 안전한 PASS 후보이며 D0 대비 소폭 개선 신호가 있으나, bootstrap delta CI가 0을 포함해 확정적 개선으로 결론내리기 어렵다.
- **A1 해석:** 성능이 일부 개선되어 보여도 description-only AUC/lift가 매우 높아(프록시) 채택하면 안 된다.
- **통계 한계:** 본 bootstrap은 eval 샘플 재표본 기반이다. 학습 시드 변동까지 포함한 multi-seed 검증은 별도 필요.
- **실험 한계:** D2/A2/X1은 미실행(폴더 없음). X1은 실행 시에도 diagnostic-only로만 해석해야 함.
- **수치 주의:** Step1의 기존 비교표 값(`0.933834`)과 분석 재학습 값(`0.932434`)이 다를 수 있으므로, 문서 내 비교는 동일 산출물 출처끼리 맞춰 해석했다.

---

## 8) 최종 결론 / 다음 단계
### 최종 결론
- **PCA:** 16 선정 근거는 확보됨(현재 캐시/기준 기준).
- **Description 효과:** T2(설명문 있음)는 D0(없음) 대비 안전하지만, 성능 개선은 작고 통계적으로 확정되지 않음.
- **채택 판단:** A1은 FAIL 제외. 현 시점에서는 T2를 “보수적 후보”로만 유지하고, 성능 우위 확정은 보류.

### 다음 단계 (권장)
1. D0 vs T2에 대해 multi-seed 재학습(동일 데이터/동일 설정)으로 학습 랜덤성 포함 검증.
2. D2(통제) / A2(위험군 확인) / X1(진단 only)을 필요 시 추가 실행해 게이트/상한선 근거 보강.
3. 설명문 트랙과 별개로 비텍스트 피처(그래프/시계열 집계) 개선 트랙을 병행.
