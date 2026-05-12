# 프로젝트 성능 이상(AUC 1.0) 해결을 위한 수정 계획서 (have_to_fix.md)

## 1. 용어의 재정의 (Terminology)
논리적 오류를 방지하기 위해 프로젝트 내 시점 관련 용어를 다음과 같이 엄격히 구분합니다.

*   **Cut-off Date (데이터 차단 시점)**: 모델이 예측을 수행하는 '현재' 시점. 모든 피처(원인)는 이 날짜 이전의 데이터로만 생성되어야 함.
*   **Reference Date (이탈 판정 기준일)**: 이탈 여부를 최종 확정 짓는 '미래' 시점. (현재 프로젝트의 정의 유지)
*   **Churn Window (이탈 관측 기간)**: `Cut-off Date`부터 `Reference Date` 사이의 기간. 이 기간의 행동이 라벨(결과)이 됨.

---

## 2. 문제 정의 (The Problem)
현재 AUC 1.0이 나오는 근본 원인은 **`Cut-off Date`와 `Reference Date`가 동일하게 설정**되어 있기 때문입니다. 즉, 미래에 일어난 결과가 피처에 포함되는 **데이터 누수(Data Leakage)**가 발생하고 있습니다.

### 핵심 증상
*   **Target Leakage**: `Cut-off Date`를 시뮬레이션 종료 시점으로 설정하여, 이미 이탈한 사람의 '활동 없음' 기록이 피처에 반영됨.
*   **Direct Leakage**: `Reference Date` 기준으로 계산된 `recency` 피처가 이탈 여부(Label)를 직접적으로 노출함.
*   **Looking at Silence**: 딥러닝 모델이 `Cut-off Date` 이후의 침묵(Zero events)을 학습함.

---

## 3. 주요 수정 대상 및 내용

### [A] 데이터 생성 및 라벨링 로직 (`src/data/generator.py`)
*   **현상**: 시뮬레이션 종료 시점(Reference Date)만 존재함.
*   **수정 사항**: **`Cut-off Date`** 개념을 도입하여 학습 데이터를 분리.
*   **방법**:
    *   라벨은 `Reference Date` 기준으로 판정하되, 피처 학습을 위한 시점은 그보다 과거인 `Cut-off Date`로 설정하는 인터페이스 마련.

### [B] 피처 생성 로직 (`src/features/feature_engineering.py`)
*   **현상**: `reference_date`라는 이름으로 종료 시점 데이터를 모두 사용함.
*   **수정 사항**: 모든 피처 계산은 반드시 **`Cut-off Date` 이전의 데이터**만 사용하도록 변경.
*   **방법**:
    *   `compute_all_features`의 인자명을 `cut_off_date`로 변경하고, 해당 날짜 이후의 모든 이벤트를 필터링한 후 피처를 계산함.
    *   `recency`는 `cut_off_date`를 기준으로 마지막 구매일과의 차이를 계산하여 '예측 시점에서의 경과일'로 변경.

### [C] 딥러닝 시퀀스 전처리 (`src/models/sequence_utils.py`)
*   **수정 사항**: **`Cut-off Date` 직전 N개월**의 행동 로그만 시퀀스로 사용.
*   **방법**: `Cut-off Date` 이후에 발생한 이벤트는 시퀀스 생성 시 원천 차단하여 미래 정보 유입 방지.

### [D] 파이프라인 통합 실행 (`src/main.py`)
*   **수정 사항**: **Point-in-Time Split** 아키텍처 도입.
*   **방법**:
    *   `Reference Date`(종료일)보다 30일 앞선 시점을 `Cut-off Date`로 설정.
    *   Feature(`Cut-off Date` 이전 데이터) -> Label(`Cut-off Date`~`Reference Date` 사이의 결과) 구조로 학습 데이터셋 재구성.

