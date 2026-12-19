<div align="center">

# 강원Way 관광지 추천 모델

**자연어 한 문장으로 강원도 관광지를 추천합니다**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Sentence-BERT](https://img.shields.io/badge/Sentence--BERT-7B5EA7?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

한신대학교 캡스톤 디자인 졸업작품 **강원Way**(2025)에서<br>
제가 맡은 **추천 알고리즘** 부분만 올렸습니다.

</div>

<br>

## 한눈에 보기

| 관광지 | 임베딩 | 태그 예측 | 서빙 |
|:--:|:--:|:--:|:--:|
| **999곳** | **768차원** SBERT | **XGBoost** | **Flask** API |

<br>

## 추천 흐름

```
"봄에 혼자 조용한 산에서 힐링하고 싶어요"
        │
        ├─ 쿼리 파싱 ── {계절: 봄, 자연: 산, 분위기: 힐링, 대상: 혼자}
        ├─ SBERT 임베딩 ── 관광지 999곳과 코사인 유사도
        └─ XGBoost ── 관광지 태그 예측
        │
        ▼
  점수 = 0.5 × 의미 유사도 + 0.3 × 태그 일치(Jaccard) + 0.2 × 예측 점수 + 이미지 보너스
```

<br>

## 사용 기술

| 구성 | 기술 | 설명 |
|:--|:--|:--|
| 임베딩 | ![SBERT](https://img.shields.io/badge/Sentence--BERT-7B5EA7?style=flat-square) | `jhgan/ko-sroberta-multitask` (768차원) |
| 태그 예측 | ![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square) | 계절(단일), 자연·분위기·대상(다중 레이블) |
| 서빙 | ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) | `/recommend` · `/health` · `/clear-cache` |
| 최적화 | ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) | 쿼리 결과 캐싱, 행렬 연산 |

<br>

## 결과

### 추천 예시 — `정동진에서 해돋이 보고 바다 구경`

| 순위 | 장소 | 최종 점수 |
|:--:|:--|:--:|
| 1 | 강문해변 | 0.741 |
| 2 | 금진항(강릉) | 0.740 |
| 3 | 원포리해변 | 0.735 |

다른 쿼리 결과는 [`examples/`](examples)에서 볼 수 있습니다.

### 768차원 vs 256차원(PCA)

256차원으로 줄이면 메모리는 **66.7%** 줄지만 최종 점수가 **27.9%** 떨어져서 768차원을 유지했습니다.

<div align="center">
<img src="images/dim_compare_768_vs_256.png" width="720" />
</div>

### 성능 비교 요약

| 항목 | 768차원 | 256차원 | 변화 |
|:--|:--:|:--:|:--:|
| 메모리 사용량 | 2.93 MB | 0.98 MB | **-66.7%** |
| PCA 분산 보존율 | - | 72.14% | - |
| 검색 속도 | - | - | ~3배 빠름 (추정) |

| 성능 지표 | 256차원 변화 |
|:--|:--:|
| 하이브리드 점수 | -27.86% |
| 유사도 | -49.06% |
| 태그 | -6.67% |
| 고품질 매칭 | -100.00% |
| 강한 태그 매칭 | 0.00% |

> **결론** — 메모리는 줄지만 추천 품질이 크게 떨어져서 **768차원을 유지**했습니다.

<br>

## 실행

```bash
pip install -r requirements.txt
jupyter notebook gangwon_recommender.ipynb
```

> 관광지 데이터는 저장소에 포함하지 않았습니다.<br>
> 한국관광공사 [TourAPI](https://api.visitkorea.or.kr)로 강원도 관광지 1,000곳을 수집하고 태그를 붙여 `data/gangwon_matching_results_sorted.xlsx`로 두면 실행됩니다.
