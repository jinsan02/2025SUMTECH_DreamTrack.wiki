# DreamTrack · 설계와 검증

## 데이터 구조

설문 JSON → 진단 Markdown → 심층 질문 JSON → 로드맵 JSON. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["설문 JSON"] --> N1["진단 Markdown"] --> N2["심층 질문 JSON"] --> N3["로드맵 JSON"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["설문 JSON"] --> N1["진단 리포트"] --> N2["심층 응답"] --> N3["로드맵과 퀴즈"]
```

24문항을 리포트로 만들고, 리포트에서 나온 심층 질문에 학생이 답합니다. 이 답과 첫 리포트를 합쳐 14일 로드맵 JSON을 만들고 퀴즈 입력으로 넘깁니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 설문 입력 | [docs/img/survey.svg](https://github.com/jinsan02/2025SUMTECH_DreamTrack/blob/0ede5c07cc6634ba049097e690bfdb310d7b7a62/docs/img/survey.svg) |
| 단계별 계약 | [docs/img/pipeline.svg](https://github.com/jinsan02/2025SUMTECH_DreamTrack/blob/0ede5c07cc6634ba049097e690bfdb310d7b7a62/docs/img/pipeline.svg) |
| 실행 코드 | [main.py](https://github.com/jinsan02/2025SUMTECH_DreamTrack/blob/0ede5c07cc6634ba049097e690bfdb310d7b7a62/main.py) |

## 검증 결과와 범위

5인 팀으로 SUMTECH 장려상을 받았습니다. 구현한 결과는 단계별 리포트·질문·로드맵·퀴즈이며 실제 진로 개선 효과는 평가하지 않았습니다.

[기존 상세 문서](https://github.com/jinsan02/2025SUMTECH_DreamTrack/blob/0ede5c07cc6634ba049097e690bfdb310d7b7a62/README.md)

## 결과를 다시 확인하는 방법

심층 질문에 고등학생이 답할 수 있는지, 답변이 로드맵에 연결되는지, 기간이 14일인지 확인합니다. 중간 JSON의 필드가 바뀌면 어느 다음 단계가 영향을 받는지도 살핍니다.
