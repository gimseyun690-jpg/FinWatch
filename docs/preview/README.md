# FinWatch에서 브리핑의 근거 확인하기

[프로젝트 소개](../../README.md) · [개발 환경](../DEVELOPMENT.md)

2026년 7월, 공개 배포한 FinWatch에서 SK하이닉스(KRX 000660)를 조회한 기록입니다. 7월 23일의 일봉과 AI 브리핑을 대조하고, 뉴스 근거가 포함된 7월 21일 브리핑과 비교합니다.

## 1. 차트에서 하루 등락률과 추세 비교하기

7월 23일 종가는 전일보다 **4.86% 오른 1,919,000원**이었습니다. 오른쪽 카드에 표시된 5일 평균은 1,838,200원, 20일 평균은 2,202,850원입니다. [이동평균선 판정 규칙](../../backend/src/main/java/com/finwatch/technical/TechnicalAnalysisCalculator.java)에 따라 종가와 5일 평균이 모두 20일 평균을 밑돌면 ‘매도’ 신호가 표시됩니다.

![7월 23일 SK하이닉스 3개월 일봉, 이동평균선과 거래량, 기술지표 요약](technical-20260723.png)

## 2. 브리핑에서 ‘주의’가 표시된 이유 찾기

같은 종목에서 ‘오늘의 변화 브리핑’을 열면 AI 요약 아래에 추세, 거래량, 뉴스 등 일곱 항목이 나옵니다. 앱에서 각 카드의 번호를 누르면 [서버가 계산한 근거](../../backend/src/main/java/com/finwatch/ai/service/DailyBriefingSnapshotFactory.java)를 펼쳐 볼 수 있습니다.

![7월 23일 브리핑에 표시된 추세 주의와 거래량 미동반, 항목별 근거 번호](briefing.png)

| 확인할 항목 | 앱에서 누를 번호 | 판정 근거 |
| --- | --- | --- |
| 추세 · 주의 | `T1` 종가, `T2` 이동평균 | 전일보다 올랐지만 종가와 5일 평균이 20일 평균보다 낮습니다. |
| 거래량 · 미동반 | `T1` 종가, `T6` 거래량 | 주가는 올랐지만 거래량은 408.2만 주로 20일 평균 613.6만 주보다 적습니다. |
| 뉴스 · 없음 | 해당 없음 | 이 브리핑에 반영된 신규 뉴스 분석이 없습니다. |

## 3. 뉴스가 있는 날의 요약과 비교하기

7월 21일 브리핑에는 뉴스 분석 한 건이 포함됐습니다. AI 요약 아래에 종가 변화를 가리키는 `T1`과 기사 분석을 가리키는 `N1`이 함께 표시됩니다. 앱에서 `N1`을 선택하면 요약에 쓰인 기사 제목과 출처를 확인할 수 있습니다.

![7월 21일 브리핑의 AI 요약과 뉴스 카드 양쪽에 같은 N1 근거가 표시된 화면](briefing-20260721.png)

[근거 번호를 여는 화면 코드](../../frontend/src/components/DailyChangeBriefing.tsx) · [AI 응답 검증](../../backend/src/main/java/com/finwatch/ai/provider/DailyBriefingResponseValidator.java) · [뉴스 근거 및 재요청 테스트](../../backend/src/test/java/com/finwatch/ai/api/AiDailyChangeBriefingIntegrationTest.java)

화면 속 신호는 당시 프로그램의 계산 결과입니다. 특정 종목의 매수나 매도를 권유하지 않습니다.
