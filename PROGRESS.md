# 진행 기록 (Progress Log)

단계를 마칠 때마다 무엇을 했고 무엇을 배웠는지 기록합니다. 완성된 코드는 노트북에,
"왜 그렇게 했는지"는 여기에 남깁니다.

## 2단계 — 데이터 이해 (Data Understanding) — 2026-08-09

**노트북**: `notebooks/01_data_understanding.ipynb`

- 원본 `data/raw/ElectraHub_Data.csv` 를 불러와 구조(3,000행 × 16열)와 각 컬럼의 자료형을 확인.
- 16개 컬럼 각각의 의미를 정리한 데이터 딕셔너리(data dictionary)를 markdown 표로 남김
  (`Region`, `Product_Category`, `Campaign_Engagement_Score`, `Sales` 등).
- 결측치(missing value)·완전 중복 행(duplicate row) 여부 확인 — 둘 다 0건.
- `describe()` 로 수치형 컬럼의 분포 요약(평균, 사분위수 등)을 확인.
- **발견한 특이점**: `Sales`의 최댓값이 정확히 40,000이고, 전체의 약 2.6%(79건)가 이 값에
  몰려 있음 → 상한 절단(censoring) 가능성. 자연스러운 매출 분포라면 최댓값 근처에서 빈도가
  줄어야 하는데, 오히려 뭉쳐 있는 형태.
- 평균(mean)과 중앙값(median)을 컬럼별로 비교해 어느 변수가 한쪽으로 치우쳐(skewed)
  있는지 가늠.

**다음 단계**: 3단계(`02_preprocessing.ipynb`) — 결측치/이상값 재확인 후 정리 계획을
먼저 제안받고 검토한 뒤 실행.
