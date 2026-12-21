# 인공지능을 위한 통계학과 수학 — 실습 자료

책 「인공지능을 위한 통계학과 수학」(7장 20강)의 **예제·실습 자료** 저장소입니다.
강마다 실습 데이터(CSV), 실습 학습지(Jupyter 노트북), 확인 문항지가 들어 있습니다.

같은 책을 직업훈련 과정(40시간, 20차시)의 교재로도 씁니다. 책의 **N강이 훈련 과정의 N차시**와 같으므로,
훈련생은 아래 표에서 자기 차시 번호를 그대로 찾으면 됩니다.

> 이 저장소는 공개 저장소입니다. 연습문제 정답과 해설은 책에 있습니다. 훈련 과정의 형성평가 정답·채점 기준·정답 노트북은 담당 교·강사가 별도로 관리합니다.

## 폴더 구성

| 폴더 | 내용 |
|---|---|
| `data/chNN/` | 장(章)별 실습 데이터 CSV (UTF-8 BOM, 엑셀에서도 한글이 깨지지 않음) |
| `worksheets/` | 강(차시)별 실습 학습지 `LNN_worksheet.ipynb` |
| `quizzes/` | 강(차시)별 확인 문항지(훈련 과정의 형성평가) `LNN_quiz.docx`(인쇄용), `LNN_quiz.md`(화면용) |

## 학습지 여는 방법

1. 아래 표에서 해당 강(차시)의 **Colab** 링크를 누릅니다. (Google 계정 필요)
2. 상단 메뉴 **[Drive에 사본 저장]** 을 눌러 내 사본으로 작업합니다.
3. 위에서부터 셀을 차례로 실행하고, 각 단계의 **예상 결과** 토글과 내 결과를 비교합니다.
4. 마지막의 **✍️ 실습 기록지**를 채웁니다(훈련 과정에서는 이 기록지를 제출합니다).

데이터가 필요한 강은 학습지 첫 셀이 이 저장소에서 CSV를 자동으로 내려받습니다.
인터넷이 막힌 환경에서는 `data/` 폴더의 CSV를 직접 내려받아 노트북과 같은 폴더에 두십시오.

## 강(차시)별 자료

| 강(차시) | 주제 | 학습지 | 데이터 |
|---|---|---|---|
| 1 | AI는 왜 수학과 통계를 필요로 하는가 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L01_worksheet.ipynb) | [`l01_bakery_sales.csv`](data/ch01/l01_bakery_sales.csv) |
| 2 | NumPy·Pandas로 데이터 다루기 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L02_worksheet.ipynb) | [`air_quality.csv`](data/ch01/air_quality.csv), [`delivery_8regions.csv`](data/ch01/delivery_8regions.csv) |
| 3 | 대푯값과 평균의 함정 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L03_worksheet.ipynb) | [`l03_customer_purchases.csv`](data/ch02/l03_customer_purchases.csv) |
| 4 | 산포도, 분포 시각화와 이상치 탐지 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L04_worksheet.ipynb) | [`l04_delivery_hours.csv`](data/ch02/l04_delivery_hours.csv) |
| 5 | 상관분석과 ‘상관≠인과’ | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L05_worksheet.ipynb) | [`l05_store_daily.csv`](data/ch02/l05_store_daily.csv), [`l05_anscombe.csv`](data/ch02/l05_anscombe.csv) |
| 6 | 확률, 조건부 확률과 베이즈 정리 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L06_worksheet.ipynb) | [`l06_coupon_repurchase.csv`](data/ch03/l06_coupon_repurchase.csv) |
| 7 | 이산·연속 확률분포 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L07_worksheet.ipynb) | 코드 안에서 생성 |
| 8 | 표본분포와 중심극한정리 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L08_worksheet.ipynb) | [`l08_wait_time_population.csv`](data/ch03/l08_wait_time_population.csv) |
| 9 | 점추정과 신뢰구간 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L09_worksheet.ipynb) | [`l09_usage_minutes.csv`](data/ch04/l09_usage_minutes.csv) |
| 10 | 가설검정과 t-검정 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L10_worksheet.ipynb) | [`l10_handling_time_paired.csv`](data/ch04/l10_handling_time_paired.csv), [`l10_handling_time_two_groups.csv`](data/ch04/l10_handling_time_two_groups.csv) |
| 11 | A/B 테스트 설계와 분석 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L11_worksheet.ipynb) | [`l11_ab_test.csv`](data/ch04/l11_ab_test.csv) |
| 12 | 벡터·행렬 기초와 유사도 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L12_worksheet.ipynb) | [`l12_ratings.csv`](data/ch05/l12_ratings.csv), [`l12_faq.csv`](data/ch05/l12_faq.csv) |
| 13 | 스케일링과 차원 축소(PCA) 맛보기 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L13_worksheet.ipynb) | [`l13_apartment_area_price.csv`](data/ch05/l13_apartment_area_price.csv), [`l13_wine.csv`](data/ch05/l13_wine.csv) |
| 14 | 함수, 미분과 편미분 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L14_worksheet.ipynb) | 코드 안에서 생성 |
| 15 | 손실함수와 경사하강법의 원리 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L15_worksheet.ipynb) | [`l15_delivery_minutes.csv`](data/ch06/l15_delivery_minutes.csv) |
| 16 | 경사하강법 직접 구현과 학습률 실험 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L16_worksheet.ipynb) | [`l16_points.csv`](data/ch06/l16_points.csv) |
| 17 | 선형회귀와 로지스틱 회귀 맛보기 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L17_worksheet.ipynb) | [`l17_apartments.csv`](data/ch06/l17_apartments.csv) |
| 18 | 문제 정의와 탐색적 분석 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L18_worksheet.ipynb) | [`bike_daily.csv`](data/ch07/bike_daily.csv) |
| 19 | 통계 검정과 예측 모델링 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L19_worksheet.ipynb) | [`bike_daily.csv`](data/ch07/bike_daily.csv) |
| 20 | 포트폴리오 정리와 발표 | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/L20_worksheet.ipynb) | 코드 안에서 생성 |
| 부록 A | 수학 기초 다지기(수식 기호·Σ·지수와 로그) | [Colab](https://colab.research.google.com/github/KJS0619/ai-stats-math-practice/blob/main/worksheets/appendix_A_worksheet.ipynb) | 코드 안에서 생성 |

7강·14강·20강과 부록 A는 데이터를 코드 안에서 만들거나 직접 입력합니다. 부록 A 학습지는 수업 시간에 따로 배정하지 않은 혼자 학습용으로, 고교 수학이 낯설다면 12강 전에 1~2단계, 14강 전에 3~4단계를 해 보십시오.

## 데이터 출처와 이용 안내

- 별도 표시가 없는 CSV는 **이 책의 예제용으로 만든 가상(모의) 데이터**입니다. 실제 기관·기업·개인의 자료가 아니며, 수치는 교재 설명을 재현하도록 생성했습니다.
- `l05_anscombe.csv`: Anscombe(1973)의 앤스컴 콰르텟 데이터입니다.
- `l13_wine.csv`: UCI Machine Learning Repository의 Wine 데이터(scikit-learn `load_wine`과 동일)입니다. 원 데이터의 이용 조건은 UCI 저장소 안내를 따릅니다(CC BY 4.0, 이용 전 최신 조건 확인 권장).
- 가상 데이터라도 실제 업무 데이터를 다룰 때와 같은 태도로 개인정보·편향 문제를 함께 점검해 보십시오.

## 문의

훈련 과정 수강생은 수업·자료 관련 문의를 담당 교·강사에게 하십시오.
