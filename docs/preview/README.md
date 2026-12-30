# FinWatch 화면 둘러보기

[프로젝트 소개](../../README.md) · [개발 환경](../DEVELOPMENT.md)

아래는 동일한 React 앱에 서로 다른 Playwright 테스트 데이터를 넣어 촬영한 화면입니다. 실제 계좌와 투자 성과, 외부 AI 요금은 포함하지 않습니다.

## 1. 관심 종목에서 차트 열기

[대시보드](../evidence/18-desktop-dashboard.png)에서 관심 종목의 가격과 알림을 확인합니다. 종목을 열면 같은 화면에서 일봉·주봉·월봉을 바꾸고, 이동평균선이나 거래량을 선택할 수 있습니다.

[![일봉 차트와 종목 비중, AI 기술지표 해설 비교](overview.webp)](../evidence/18-desktop-technical.png)

[기술지표 화면 전체 보기](../evidence/18-desktop-technical.png) · [모바일 대시보드](../evidence/18-mobile-dashboard.png)

## 2. 브리핑에서 상반된 신호 확인하기

‘오늘의 변화 생성’을 누른 뒤 근거 목록을 펼친 모습입니다. **T1**은 전일 종가와 오늘 종가를, **T3**는 상대강도지수(RSI)의 변화를 가리킵니다. 이 예시에서는 상승 흐름과 과열 주의가 함께 표시됩니다.

![오늘의 변화 브리핑과 실제 입력값을 함께 보여 주는 근거 목록](briefing.png)

## 3. 같은 입력으로 해설 다시 요청하기

기술지표 해설을 다시 요청했을 때 캐시를 사용한 경우입니다. 두 번째에는 저장한 해설을 돌려주고 이번 요청에 사용한 토큰을 0으로 표시합니다. 실제 공급자가 청구한 금액은 이 화면에서 확인할 수 없습니다.

| 첫 요청 | 같은 입력으로 재요청 |
| --- | --- |
| ![첫 요청에서 해설을 새로 생성한 화면](../evidence/18-ai-cache-miss.png) | ![캐시를 사용해 추가 토큰이 없는 상태](../evidence/18-ai-cache-hit.png) |

[공급자 오류 화면](../evidence/18-ai-provider-failure.png) · [화면 테스트](../../frontend/e2e/dashboard.spec.ts) · [서버 재사용 테스트](../../backend/src/test/java/com/finwatch/ai/api/AiTechnicalExplanationIntegrationTest.java)
