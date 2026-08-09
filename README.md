# ElectraHub 선형회귀 실습 (Linear Regression Practice)

**Great Learning × The University of Texas at Austin, McCombs School of Business**
"Predictive Modeling with Machine Learning and Neural Networks" — Module 2, Week 1 실습 코스를
**처음부터 다시, 한국어로, 한 단계씩** 따라가며 이해를 확인하는 개인 학습 프로젝트입니다.

강의는 영어로 진행되어 100% 이해하지 못한 부분이 있었고, 같은 실습을 AI(Claude Code)와
함께 한국어로 다시 밟으며 각 단계에서 "무엇을, 왜" 하는지를 확인하는 것이 목적입니다.
**결과물(완성된 노트북)이 아니라 이해가 목적**이라, 진행이 빠르지 않을 수 있습니다.

> 검색을 위한 메모: Great Learning 과 The University of Texas at Austin McCombs School of
> Business 가 공동 운영하는 AI/ML 과정(Post Graduate Program) 중 Predictive Modeling with
> Machine Learning and Neural Networks 모듈의 Week 1 케이스 스터디입니다.

## 케이스 배경 — ElectraHub

ElectraHub은 미국 중견 온라인 모바일·태블릿 소매업체입니다. 마케팅팀이 그동안 Excel로
광고 캠페인과 매출의 관계를 파악해왔는데, 여러 변수를 **동시에 통제**하지 못한다는 한계에
부딪혀 다중선형회귀(Multiple Linear Regression) 도입을 검토하게 되었습니다. 결과를 받아 쓰는
사람이 비즈니스 애널리스트·매니저라 "계수를 그대로 읽을 수 있는" 선형회귀가 채택된 케이스입니다.

자세한 비즈니스 배경은 과정에서 제공된 케이스 브리프(비공개, 이 저장소에는 미포함)를 참고했습니다.

## 진행 상황

| 단계 | 노트북 | 내용 | 상태 |
|---|---|---|---|
| 1 | — | 프로젝트 셋업, 비즈니스 질문 정리 | ✅ |
| 2 | `01_data_understanding.ipynb` | 데이터 로드, 구조 파악, 데이터 딕셔너리 | ✅ |
| 3 | `02_preprocessing.ipynb` | 품질 점검 → 정리 계획 → 실행 | ⬜ |
| 4 | `03_eda_univariate.ipynb` | 단변량 EDA (히스토그램+KDE, 박스플롯, 막대그래프) | ⬜ |
| 5 | `04_eda_bivariate.ipynb` | 이변량 EDA (산점도, 범주별 박스플롯) | ⬜ |
| 6 | `05_eda_multivariate.ipynb` | 다변량 EDA (상관 히트맵, 페어플롯) | ⬜ |
| 7 | — | 모델에 넣을 변수 선정 | ⬜ |
| 8 | `06_encoding.ipynb` | 80/20 분할 → 인코딩 | ⬜ |
| 9 | `07_simple_lr.ipynb` | 단순선형회귀 3개 + 가정 점검 | ⬜ |
| 10 | `08_multiple_lr.ipynb` | 다중선형회귀 + VIF + 모델 비교 | ⬜ |
| 11 | — | 비즈니스 인사이트 HTML 리포트 | ⬜ |

각 단계를 마칠 때마다 이 표와 [PROGRESS.md](PROGRESS.md) 를 갱신하고 커밋합니다.

## 데이터에서 발견한 특이점

2단계(`01_data_understanding.ipynb`)에서 원본 데이터를 직접 조사해 확인한 내용입니다.

- 3,000행 × 16열, 결측치 0개.
- **매출(Sales)에 상한 절단(censoring)이 있습니다.** `Sales`의 최댓값이 정확히 40,000이고,
  전체의 약 2.6%(79건)가 이 값에 몰려 있습니다 — 자연스러운 분포라면 꼬리가 얇아져야 할
  자리에 값이 쌓여 있는 형태입니다. 이후 EDA·모델 평가 단계에서 고매출 구간 예측에
  영향을 줄 수 있어 계속 추적할 예정입니다.

## 폴더 구조

```
data/raw/          ← 원본 데이터 (비공개 컴패니언 저장소에 보관, 아래 참고)
data/processed/    ← 정리·분할·인코딩된 데이터 (비공개, 원본과 같은 이유)
notebooks/         ← 단계별 실습 노트북
reports/           ← 최종 HTML 비즈니스 리포트 (11단계에서 생성 예정)
```

`reference/` (강사 답안 노트북, 케이스 브리프 PDF, 정답 데이터)는 학습 무결성을 위해
이 저장소에 포함하지 않습니다.

## 원본 데이터

원본 CSV(`ElectraHub_Data.csv`)와 가공 데이터는 과정에서 제공된 케이스 자료라 이 공개
저장소에는 올리지 않았습니다. 개인적으로 다시 받아야 할 경우 비공개 저장소에 보관해두었습니다.

→ [electrahub-practice-data](https://github.com/peanutradio/electrahub-practice-data) (private, 소유자만 접근 가능)

## 관련 학습 노트

과정 전체(Week 1)에 대한 개인 강의노트를 Notion에 정리해두었습니다 (비공개 워크스페이스 —
아래 링크는 워크스페이스 접근 권한이 있는 저 자신을 위한 북마크입니다).

→ [AIML 강의노트 (Notion, private)](https://app.notion.com/p/dbab80f5c11d47eaa45b18bdf32d93c3)

## 환경

- Python 3.12, pandas / numpy / matplotlib / seaborn / statsmodels / scikit-learn / jupyter
- 노트북은 VS Code에서 직접 실행

## 진행 방식

노트북 하나를 한 번에 완성하지 않고, 한 단계씩: (1) 무엇을 왜 하는지 한국어로 설명 →
(2) 코드 작성 → (3) 실행 결과를 먼저 해석해보기 → (4) 확인 후 다음 단계, 순서로 진행합니다.
전체 규칙은 [CLAUDE.md](CLAUDE.md) 에 정리되어 있습니다.
