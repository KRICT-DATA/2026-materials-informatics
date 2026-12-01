# 14주차 실습 · 같은 피자 데이터, 두 개의 DB

코드를 쓰지 않고 위에서부터 실행만 하기

## 데이터 흐름

```
data/pizza.jsonld   (가상의 피자 가게 · 트리플 137개)
          │
          ├── 표 4개로 나눠 담기 → SQLite (RDB) → SQL
          │
          └── 그대로 읽기 → rdflib (그래프 DB) → 그림 · SPARQL
                    ↓
          같은 질문 다섯 개를 두 쪽에 묻고 비교
```

## Colab에서 실행

1. [실습 1 노트북](https://colab.research.google.com/github/KRICT-DATA/2026-materials-informatics/blob/main/week_14/practice/notebooks/01_pizza_db_graph.ipynb) 열기 · Colab이 GitHub에서 사본을 가져오므로 수정해도 원본은 바뀌지 않음
2. 첫 셀 실행 · 패키지 설치와 자료 내려받기 · "Google에서 작성하지 않았습니다" 경고는 "무시하고 실행" 클릭 · `준비 완료 · pizza.jsonld`가 찍히면 완료
3. 나머지 셀을 위에서부터 순서대로 실행 · **볼 것** 상자가 나오면 바로 위 출력 확인

막히면 런타임 메뉴의 "런타임 다시 시작" 후 첫 셀부터 다시 실행
