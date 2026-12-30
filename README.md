# FinWatch

관심 종목의 가격이 움직였을 때 차트와 뉴스, 공시를 따로 열어 같은 종목을 다시 찾는 수고를 줄이는 웹앱입니다. 종목을 한 번 선택하면 탭을 바꿔도 시장과 종목이 유지됩니다. **오늘의 변화 브리핑**에서는 AI가 무엇을 근거로 설명했는지 원래 수치까지 확인할 수 있습니다.

**[화면으로 둘러보기](docs/preview/README.md)** · [로컬 데모 실행](#로컬-데모-실행) · [개발 및 배포 안내](docs/DEVELOPMENT.md)

[![종목 차트, 자산 비중과 AI 해설 화면. 같은 입력을 다시 요청하면 캐시 상태와 이번 요청의 토큰 수가 바뀝니다.](docs/preview/overview.webp)](docs/preview/README.md)

실제 React 화면을 Playwright 예제 데이터로 캡처했습니다. 오른쪽은 첫 요청과 재요청을 4초 간격으로 비교합니다. 화면의 가격과 비용은 테스트용입니다.

## 사용자가 직접 확인할 수 있는 것

- **주가가 올랐는데 왜 주의 신호도 보일까?** [브리핑 예시](docs/preview/briefing.png)에서는 종가가 올랐지만 상대강도지수(RSI)도 65.2에서 68.4로 높아졌습니다. 사용자는 근거 번호를 눌러 두 신호에 쓰인 값을 각각 확인합니다. 근거가 없는 뉴스와 공시는 ‘없음’으로 구분합니다.
- **환율을 받지 못해도 자산 합계를 믿을 수 있을까?** 국내외 종목을 함께 보유하면 원화 환산액으로 비중을 계산합니다. 일부 종목을 환산하지 못하면 [전체 평가액과 비중 그래프](frontend/src/components/PortfolioPanel.tsx)를 숨겨 부분 합계가 총자산처럼 보이지 않게 했습니다.
- **같은 질문에도 매번 AI 비용이 들까?** [기술지표 해설](backend/src/main/java/com/finwatch/ai/service/AiTechnicalExplanationService.java)은 서버가 계산한 입력과 프롬프트 버전 등을 비교해 기존 해설을 재사용합니다. [관리자 화면](frontend/src/components/AdminAiDashboard.tsx)에서는 기능별 호출 수와 캐시 적중률, 설정 단가로 계산한 예상 비용을 확인합니다.

FinWatch는 정보 확인과 기록을 위한 시제품입니다. 실제 주문을 실행하지 않으며 예시의 신호와 해설은 투자 권유가 아닙니다.

## 운영 중 발견한 문제

종목을 고르는 목록만 열어도 서버가 모든 종목의 일봉 이력을 한 번에 읽어 메모리가 부족해졌습니다. [종목 목록](backend/src/main/java/com/finwatch/stock/api/StockController.java)을 기본 50개씩 나눠 불러오고, 현재가와 전일 대비를 계산할 때는 최근 일봉 2개만 읽도록 바꿨습니다.

[지수이동평균 계산](backend/src/main/java/com/finwatch/technical/TechnicalAnalysisCalculator.java)에서도 반복 계산 때마다 숫자의 자릿수가 늘어나는 문제를 찾아 중간값을 소수점 아래 12자리로 제한했습니다. [장애 대응 기록](docs/20_AWS_RUNBOOK.md#13-2026-09-30-메모리-장애-원인과-인수-기준)에 128MB 힙에서 일봉 10,000개를 계산한 검증 조건을 남겼습니다.

## 로컬 데모 실행

JDK 21, Node.js 22.12 이상, pnpm, Docker Compose가 필요합니다. 저장소 루트에서 터미널 두 개를 엽니다. 데모는 H2 데이터베이스와 예제 시세, 모의 AI 응답을 사용합니다. 로그인 세션을 저장할 Redis만 별도로 실행합니다.

**1. Redis와 Spring Boot API 실행** (Windows PowerShell)

```powershell
docker compose up -d redis
cd backend
.\gradlew.bat bootRun --args="--spring.profiles.active=demo"
```

macOS와 Linux에서는 마지막 줄에 `sh ./gradlew bootRun --args="--spring.profiles.active=demo"`를 사용합니다.

**2. React 앱 실행** (두 번째 터미널)

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm dev
```

[로컬 앱](http://localhost:5173)을 열고 **관리자 계정으로 로그인**을 눌러 이메일 입력란을 엽니다. 일반 사용자도 같은 양식에서 [로컬 전용 예제 계정](docs/DEVELOPMENT.md#데모-계정)으로 로그인할 수 있습니다. 관심 종목에서 **차트·기술분석 → AI 기술 해설 실행 → 같은 스냅샷 다시 해설** 순으로 진행하면 두 요청의 차이를 볼 수 있습니다.

## 코드와 검증

| 영역 | 구현 및 확인 방법 |
| --- | --- |
| 화면과 데이터 | [React·TypeScript](frontend/src) · [기술지표 계산 테스트](backend/src/test/java/com/finwatch/technical/TechnicalAnalysisCalculatorTest.java) · [화면 흐름 테스트](frontend/e2e/dashboard.spec.ts) |
| AI 결과 검증 | [브리핑 근거 검증](backend/src/main/java/com/finwatch/ai/provider/DailyBriefingResponseValidator.java) · [해설 재사용 테스트](backend/src/test/java/com/finwatch/ai/api/AiTechnicalExplanationIntegrationTest.java) |
| 저장과 배포 | [PostgreSQL 스키마](docs/04_DB_SCHEMA.md) · [Redis 캐시](backend/src/main/java/com/finwatch/ai/cache) · [AWS 배포 기록](docs/20_AWS_IMPLEMENTATION_REPORT.md) · [GitHub Actions](.github/workflows/deploy-portfolio.yml) |

`frontend`에서 `pnpm lint`와 `pnpm build`로 정적 검사와 빌드를 확인합니다. `pnpm exec playwright install chromium`으로 브라우저를 설치한 뒤 `pnpm test:e2e`와 `pnpm test:pwa`로 웹과 오프라인 동작을 확인할 수 있습니다.

백엔드 테스트에는 Redis가 필요합니다. Redis와 Docker를 실행한 상태에서 `backend`의 `.\gradlew.bat test`를 실행합니다. Testcontainers 기반 인프라 테스트를 제외하려면 `-PskipDockerTests=true`를 추가합니다. [상세 설정과 외부 데이터 공급자](docs/DEVELOPMENT.md)에서 라이브 모드와 운영 환경을 확인할 수 있습니다.
