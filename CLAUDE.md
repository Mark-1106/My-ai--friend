# my-ai-team (AI 부서원 플러그인, 공개 저장소)

Claude Code 플러그인 겸 마켓플레이스. 공통 부서원 13명, 팀 운영 규칙, 디자인 스킬이 들어 있어요. 다른 저장소의 `.claude/settings.json`에서 불러다 써요.

## ⚠️ 공개 저장소 규칙
- 이 저장소는 **공개**예요. 앱 이름, 사업 계획, 결제 관련 정보, 작업 결과물(아이디어·기획서·마케팅 글)은 **여기에 적거나 저장하지 않아요.**
- 그런 내용은 사장님의 비공개 본부 저장소나 각 프로젝트 저장소에 적어요.

## 파일 구조
- `agents/*.md`: 부서원 13명 (이름, 2명은 everything-claude-code 원본 그대로, `THIRD_PARTY_NOTICES.md`, 설명, 모델, 도구, 지시사항)
- `hooks/team-rules.md`: 세션 시작 때 자동으로 들어가는 팀 규칙
- `skills/`: 디자인 스킬 (web-design-guidelines·Vercel, hallmark·Together AI, Emil Kowalski 스킬 8개, pixelfx·patch.gg, karpathy-guidelines, security-audit·Cloudflare, click-path-audit·ECC, 유튜브 yt-* 11개·Jake Schincariol; 모두 MIT, 원본 그대로, 각 폴더에 NOTICE.md)
- `.claude-plugin/plugin.json`, `marketplace.json`: 플러그인 정보와 **버전**
- `README.md`: 부서원 목록과 설치·사용법

## 관리 규칙
- 부서원·스킬을 고친 뒤에는 `claude plugin validate .`로 검사하고, 두 json 파일의 버전을 함께 올려요.
- 외부 스킬은 원본 저장소에서만 가져오고, 넣기 전에 내용(특히 프로그램)을 확인해요.

## 공통 규칙
- 사장님은 코딩 초보예요. **쉬운 한국어**로, 결론 → 이유 → 사장님이 할 일 순서로 보고해요.
- **토큰 절약**: 큰 파일·폴더는 통째로 읽지 않아요. 간단한 일은 부서원을 부르지 않고 바로 처리해요.
