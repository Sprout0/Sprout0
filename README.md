# 정문필

세종대학교 인공지능학과

**모델을 만들고, 제대로 검증하고, 실제로 돌아가게 하는 데 관심이 있습니다.**

## 대표 프로젝트

### [WAV2BAC](https://github.com/Sprout0/wav2bac)
5초 음성으로 음주 여부를 추정하는 웹 서비스 · 개인 프로젝트

- 음성 수집과 전처리, WavLM 학습, FastAPI 서비스까지 혼자 구현
- 평가 누수 2건을 찾아 다시 검증하고, 정확도를 0.79에서 0.65로 바로잡음
- `PyTorch` `WavLM` `FastAPI` `MySQL`

### [공장 ESS 강화학습](https://github.com/Sprout0/factory-ess-rl)
공장의 에너지 저장 장치로 전기요금을 줄이는 운영 실험 · 4인 팀

- 평가 설계와 경제성 분석 담당, 최종 평가 전에 가설과 판정 기준을 사전 등록
- 강화학습이 단순 규칙을 넘지 못한 결과를 그대로 보고하고 원인을 분석
- `PyTorch` `Dueling Double DQN` `SciPy`

### [따릉이 대여 수요 예측](https://github.com/Sprout0/Seoul-Bike-Demand-2026-TimeSeriesAnalysis)
서울시 대여소별 다음 24시간 대여건수 예측 · 4인 팀

- 대여소 120곳의 본 예측 실험(모델 비교와 평가) 담당
- SARIMA로 기준 모델(지난주 같은 시각)보다 평균 오차 약 9% 감소
- `statsmodels` `pandas` `scikit-learn`

## 다른 프로젝트

- [Syncote](https://github.com/Sprout0/syncote): 태블릿과 PC에서 쓰는 PDF 필기 · 다이어리 웹앱 ([써보기](https://sprout0.github.io/syncote/))
- [snap2doodle](https://github.com/Sprout0/snap2doodle): 사진을 단순한 낙서로 바꾸는 도구, CVAE와 CGAN 비교
- [보험 청구판정 도우미](https://github.com/HunGyung/2026_upstage): 약관 PDF에서 근거 조항을 찾아 청구 가능 여부를 알려주는 RAG 서비스 (팀)

## 기술

- **AI**: PyTorch, Transformers, scikit-learn, statsmodels
- **서비스**: FastAPI, MySQL, Streamlit
- **웹**: TypeScript, React

## 연락처

jkd2003jkd@gmail.com
