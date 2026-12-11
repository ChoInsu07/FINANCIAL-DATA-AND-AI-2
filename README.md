# Part2 Embedding Dev2 (PCA 검증 + Description 실험)

`part2_embedding/` 결과를 바탕으로, **기존 MiniLM 임베딩 캐시로 PCA를 먼저 검증**한 뒤 description/컨텍스트 실험을 수행하는 폴더.

## 핵심 원칙
- 분할 고정: `baseline/features_model1.csv.gz`의 `is_train` 그대로 사용 (`tx_id` 정렬)
- 누수 금지: description/context 생성에 `y`, `is_laundering`, `pattern`, `pattern_id` 사용 금지 (X1은 진단용 예외, 채택 불가)
- PCA: **Train만 fit → 전체 transform**
- Stage A 공통: 임베딩 모델 고정 `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`
- 비교 기준: Step1 baseline + D1(v2 재기준화)

## 실행 순서
1. `notebooks/Part2_PCA_validation.ipynb` (기존 v1/v2/v3 MiniLM 캐시 사용, **재임베딩 없음**) → `outputs/pca_sensitivity/pca_selected.json`의 `PCA_N` 확정
2. `notebooks/Part2_D0_no_desc.ipynb`
3. `notebooks/Part2_D1_v2_rebaseline.ipynb` (확정 PCA_N으로 v2 재기준화)
4. `notebooks/Part2_D2_neutral_fixed.ipynb`
5. `notebooks/Part2_T1_type_deterministic.ipynb`
6. `notebooks/Part2_T2_v2_hash_deterministic.ipynb`
7. `notebooks/Part2_A1_amount_scenario.ipynb` (desc_only_auc 경고/실패 시 A2 생략)
8. `notebooks/Part2_A2_type_amount_scenario.ipynb` (조건부)
9. `notebooks/Part2_R1_fact_context.ipynb`
10. `notebooks/Part2_X1_label_leak_diagnostic.ipynb` (진단용, 채택 불가)
11. `notebooks/Part2_compare_all.ipynb`

## 공통 재검증 게이트
- 무결성: 122,149행, tx_id 1:1/누락/중복 없음, 빈 context/description 없음
- 누수: 라벨/패턴 컬럼 미사용, 금지어 없음
- desc-only AUC: `<=0.55` 통과 / `0.55~0.60` 경고 / `>0.60` 실패
- 성능: AP, P/R@200·500·1000, FP@1000, $Recall@1000, cycle/pass@500/1000

## Colab
- 이 폴더를 Google Drive `MyDrive/part2_embedding_dev2`에 업로드 후 Run All.
- PCA 검증 노트북은 기존 캐시가 필요합니다.
  - 권장(Drive): `MyDrive/part2_embedding_dev2/existing_results_part2_embedding/v*/embeddings.npz`
  - 호환: `MyDrive/part2_embedding/outputs/v*/embeddings.npz`
