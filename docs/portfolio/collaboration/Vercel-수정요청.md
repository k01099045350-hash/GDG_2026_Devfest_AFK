Vercel 확인해 보니 수정할 게 있어서 정리했어요 🙏 (순서대로 해 주시면 돼요)

**지금 문제**
받은 링크(commonground-aaql762z4…)를 열면 /demo 첫 버튼("예시 프로젝트로 체험")에서
"Authentication adapter is not connected" 오류가 나요.
→ 배포된 코드가 feat/cg-01-integration 시점이라, 로그인 처리 기능이 아직 연결 안 된 버전이에요.
   그래서 API 키를 넣어도 이 오류는 안 없어져요. (DB 주소는 들어가 있는 걸로 보여요)
→ 그리고 이 링크는 그 시점에 고정된 주소라, 다시 배포해도 이 주소 내용은 안 바뀌어요.

**1. 코드: 로그인 기능 들어간 버전을 main에 합치기**
- feat/analyzer-bridge (로그인 + MCP + AI 분석 포함) → main 병합
- main에는 오늘 프런트 최신 작업(결정 카드, 핵심/일반 구분)도 이미 들어가 있어요

**2. Vercel: main 브랜치로 다시 배포**
- Settings → Git에서 Production Branch가 main인지 확인
- Deployments → 최신 main 커밋으로 Redeploy
- 배포 후 **새 주소**(가능하면 해시 없는 Production 주소) 알려 주세요

**3. Vercel 환경변수 확인 (Settings → Environment Variables)**
코드에서 읽는 값들이에요.
- DATABASE_URL (이미 있는 것 같아요)
- APP_ORIGIN = 배포된 사이트 주소 (예: https://commonground-xxx.vercel.app)
- TOKEN_HASH_SECRET = 아무 긴 랜덤 문자열
- GEMINI_API_KEY (연결해 주셨다고 들었어요 👍)
- NEXT_PUBLIC_CG_DATA_SOURCE = api, NEXT_PUBLIC_CG_API_BASE = (같은 사이트면 비워 두거나 사이트 주소)
※ 환경변수 바꾼 뒤에는 꼭 다시 배포해야 반영돼요

**4. DB 마이그레이션 적용**
- supabase/migrations/202612050001_intent.sql (docs/integration.md 참고)

**5. 공개 설정 (심사용)**
- 지금은 Vercel 로그인한 사람만 볼 수 있어요
- 심사위원이 봐야 하면 Settings → Deployment Protection 끄거나 공유 링크 만들어 주세요

**⚠️ 같이 알아 두실 것**
- 새 프런트는 /demo 기본값이 "자동 진행"인데, 지금 서버(analyzer-bridge)는 auto를 거부해요.
  서버 쪽 "핵심은 사람 승인, 일반만 자동" 규칙이 아직 없으면 예시 불러오기에서 오류가 날 수 있어요.
  급하면 서버가 auto 요청을 manual로 받아 주기만 해도 데모는 돌아가요.
- 발표 전까지 서버 연결이 어려우면 플랜 B:
  NEXT_PUBLIC_CG_DATA_SOURCE 환경변수만 빼고 배포하면 서버 없이 예시 데이터로 데모가 끝까지 돌아가요
  (화면에 "개발용 fixture 모드"라고 표시돼요)

배포 끝나면 새 주소 알려 주세요. 바로 처음부터 끝까지 확인할게요!
