# CommonGround (발표명: AgentSync)

> **Git은 코드를 동기화하고, CommonGround는 의도를 동기화합니다.**
> GDG DevFest 2026 해커톤 "AFK - Away From Keyboard" · Team 34 · 2026. 12. 05

여러 사람이 각자의 AI 코딩 에이전트(Claude Code, Cursor 등)로 한 프로젝트를 만들 때, 누군가 **기획 의도(요구사항·API 계약)** 를 바꾸면
① 영향받는 에이전트를 찾아 알리고 ② 그 에이전트가 바뀐 의도를 **제대로 이해했는지 확인**하고 ③ 실제로 반영할 때까지 추적하는 서비스입니다.

**이 저장소는 팀 저장소의 사본에 제 포트폴리오 자료를 더한 것입니다.** 저는 **프런트엔드**를 맡았습니다.

| 링크 | |
|---|---|
| 팀 원본 저장소 | https://github.com/GDG-2026-Devfest-AFK-team34/GDG_2026_Devfest_AFK |
| 배포 사이트 (Vercel) | https://commonground-aaql762z4-luden127s-projects.vercel.app/ — 팀원 계정의 미리보기 배포라 Vercel 로그인을 요구할 수 있고, 백엔드 연동 이전 시점 버전입니다 |
| 발표 자료 | [docs/presentation/AgentSync_DevFest2026_발표자료.html](docs/presentation/AgentSync_DevFest2026_발표자료.html) (내려받아 브라우저로 열고 ←/→ 키로 넘김) |
| 해커톤 제안서 | [docs/portfolio/CommonGround_해커톤_제안서.pdf](docs/portfolio/CommonGround_해커톤_제안서.pdf) |
| 팀 원래 README | [docs/TEAM_README.md](docs/TEAM_README.md) |

---

## 화면

| 결정 카드 (핵심 의도는 사람이 한 번만 승인) | 변경 전·후 미리보기 |
|---|---|
| ![결정 카드](docs/portfolio/screenshots/04-decision-card.png) | ![미리보기](docs/portfolio/screenshots/06-preview-after.png) |

| 영향 분석 (요구사항 변경 → 영향받는 에이전트와 근거) | 에이전트 이해 확인 (Semantic Handshake) |
|---|---|
| ![영향 분석](docs/portfolio/screenshots/03-impact-analysis.png) | ![이해 확인](docs/portfolio/screenshots/07-handshake.png) |

| 프로젝트 개요 ("사람 확인 필요"만 모아 보기) | 변경 상세 | 의도 목록·중요도 지정 |
|---|---|---|
| ![개요](docs/portfolio/screenshots/08-overview.png) | ![변경 상세](docs/portfolio/screenshots/09-change-detail.png) | ![의도](docs/portfolio/screenshots/10-intent-registry.png) |

그 밖의 화면: [소개](docs/portfolio/screenshots/01-intro.png) · [데모 시작](docs/portfolio/screenshots/02-demo-start.png) · [미리보기(변경 전)](docs/portfolio/screenshots/05-preview-before.png) · [모바일](docs/portfolio/screenshots/11-mobile-demo.png)

---

## 제가 한 일 (Frontend)

하루 동안 커밋 5개, 약 4,500줄을 추가했습니다 (`src/features/commonground`, `src/components/cg`, `src/app/{demo,intro,projects}`).

### 1. 심사용 데모와 대시보드
- `/demo`: 예시 불러오기 → 변경 영향 분석 → 검토 후 승인 → 에이전트 이해 확인, **4단계를 클릭만으로** 체험
- `/projects/[id]`: 개요 · 의도 · 변경 · 에이전트 화면. 로딩·빈 상태·오류·모바일 상태 모두 처리
- 백엔드가 준비되기 전에도 전체 흐름을 볼 수 있도록 **브라우저 fixture 모드**를 만들고, 화면 상단에 "개발용 fixture 모드 · 실제 AI 분석 아님"을 항상 표시
- 환경변수 하나로 실제 서버(`/api/v1`)로 전환. **서버 요청이 실패해도 가짜 데이터로 몰래 바꾸지 않고** 오류와 재시도를 보여 줌

### 2. 의도 동기화 기능
- **Intent Diff**: 자연어 요구사항은 단어 단위 비교(LCS), API 계약은 JSON 경로별 비교
- **Context Drift**: 각 에이전트가 최신 승인 버전을 명시적으로 확인했는지 SYNCED / STALE / UNKNOWN으로 표시 (조회만으로는 확인으로 치지 않음)
- **Semantic Handshake**: 에이전트가 제출한 "이해한 내용"을 바뀐 의도와 대조해, 데모에서 Testing 에이전트가 "관리자"를 빠뜨린 것을 감지 → 사람이 답변 → 에이전트가 다시 제출
- **검증 타임라인**: 전달 → 의도 확인 → 적용 계획 → 구현 보고 → 사람 확인을 서로 다른 단계로 표시

### 3. "핵심은 사람이, 나머지는 자동으로"
팀 논의에서 "매번 사람이 두 번 승인하면 병목이고, 여러 번 물으면 결국 읽지 않고 수락한다"는 의견이 나와 승인 방식을 다시 설계했습니다.
- **결정 카드**: 한 줄 요약 · 진행하면 생기는 일 · 확인할 위험 · 변경 전·후 미리보기를 한 화면에 모아 **사람은 한 번만** 결정
- **핵심 판단 규칙**: ① 등록된 중요도(요구사항 = 핵심, API 계약 = 일반) ② 일반이어도 권한·결제·개인정보 관련 변경, 수정이 필요한 에이전트 3곳 이상, 기존 코드가 깨지는 변경이면 자동으로 핵심으로 올림
- 규칙은 중요도를 **올리기만** 하고, 낮추는 것은 사람(owner)만 가능. 판단 이유를 화면에 그대로 표시

### 4. 협업
- 백엔드·AI·MCP 담당과 맞출 엔드포인트, 필드, 자동 진행 규칙을 [HANDOFF.md](src/features/commonground/HANDOFF.md)에 Update 1~5로 정리
- 팀원에게 보낸 메시지 원본: [docs/portfolio/collaboration](docs/portfolio/collaboration/)
- GPT·Gemini 교차 리뷰를 받아 과장된 표현("ALIGNED" → "키워드 대조 · 의미 검증 전")과 자동 진행 안전장치를 고침
- 팀 QA E2E 테스트(Playwright) 11/11 통과 상태로 main에 병합

### 5. 초기 프로토타입
팀 Next.js 앱에 합류하기 전, 혼자 만든 정적 HTML/CSS/JS 대시보드: [prototype/static-dashboard](prototype/static-dashboard/)

---

## 실행

```bash
npm install
npm run dev
# http://localhost:3000/demo
```

- 기본값은 fixture 모드(서버 없이 브라우저에서 동작)입니다.
- 실제 서버로 붙이려면 `NEXT_PUBLIC_CG_DATA_SOURCE=api`와 백엔드 환경변수(`DATABASE_URL` 등, [docs/integration.md](docs/integration.md))가 필요합니다.

## 기술

Next.js 16 (App Router, Cache Components) · React 19 · TypeScript · Tailwind CSS 4 · lucide-react · Playwright

## 한계 (솔직하게)

- fixture 모드의 분석·요약·이해 일치 판정은 **규칙 기반이며 실제 AI가 아닙니다**. 화면에도 그렇게 표시합니다.
- 핵심/일반 판단과 결정 카드는 프런트에 먼저 구현했고, 서버 쪽 같은 규칙은 해커톤 기간 안에 완성되지 않았습니다.
- 변경 전·후 미리보기는 의도를 바탕으로 그린 것이며, 실제 코드를 실행한 결과가 아닙니다.
