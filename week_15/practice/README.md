# 15주차 실습 · 촉매 실험 데이터를 표와 그래프로

14주차 실습 1의 순서를 촉매 실험으로 반복하고, 마지막에 말로 묻기 · 코드를 쓰지 않고 실행만 하기
실험 기록은 수업용으로 만든 합성 데이터 (BET 값 포함)

## 데이터 흐름

```
data/sdl_tbox.jsonld        (틀 · 종류와 관계)
data/catalyst_runs.jsonld   (기록 · 합성 촉매 실험 4건)
          │
          ├── 표 6개로 나눠 담기 → SQLite (RDB) → SQL
          │
          └── 그대로 읽기 → rdflib (그래프 DB · 트리플 509개) → 그림 · SPARQL
                    ↓
          ⑤ 말로 묻기: 질문 → Gemini → SPARQL → 정답 질의와 비교
                    (키가 없으면 data/llm_saved.json의 저장본을 씀)
```

## Gemini API 키 발급 (무료, 신용카드 불필요)

1. [https://aistudio.google.com/apikey](https://aistudio.google.com/apikey) 에 구글 계정으로 로그인
2. **Create API key** 클릭 · 프로젝트를 고르라고 하면 아무거나 선택 (없으면 자동 생성)
3. `AIza…`로 시작하는 문자열이 키 · 복사해 두기
4. Colab에서 노트북을 연 뒤, 왼쪽 열쇠 아이콘(보안 비밀) → 이름 `GEMINI_API_KEY`, 값에 키를 붙여넣고 **노트북 액세스** 켜기

키는 비밀번호와 같음 → 노트북 셀이나 공개된 곳에 직접 붙여넣기 금지

로컬에서 돌릴 때는 이 폴더에 `.env` 파일을 만들고 `GEMINI_API_KEY=AIza...` 한 줄 넣기 · `.env.example`을 복사해 쓰면 됨

## Colab에서 실행

1. [실습 2 노트북](https://colab.research.google.com/github/KRICT-DATA/2026-materials-informatics/blob/main/week_15/practice/notebooks/02_sdl_graph_query.ipynb) 열기 · Colab이 GitHub에서 사본을 가져오므로 수정해도 원본은 바뀌지 않음
2. (선택) 위 절차로 키를 보안 비밀에 넣기
3. 첫 셀 실행 · 패키지 설치와 자료 내려받기 · "Google에서 작성하지 않았습니다" 경고는 "무시하고 실행" 클릭 · `준비 완료 · sdl_tbox.jsonld · catalyst_runs.jsonld`가 찍히면 완료
4. 나머지 셀을 위에서부터 순서대로 실행
5. ⑤에서 `키: 찾음`이면 Gemini가 질의를 새로 생성 · `없음 → 저장된 결과를 쓴다`면 저장본으로 진행 · 둘 다 정상
6. ⑤에서 생성된 질의가 실행할 때마다 조금 다를 수 있음 · 답이 정답 질의와 같은지 확인

막히면 런타임 메뉴의 "런타임 다시 시작" 후 첫 셀부터 다시 실행
