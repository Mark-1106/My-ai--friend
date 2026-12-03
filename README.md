# my-ai-team

코딩 초보 사장님을 위한 **AI 부서원 13명** 모음입니다.
Claude Code에 한 번 설치하면 모든 프로젝트에서 쓸 수 있어요.

## 설치

Claude Code에서 아래 두 줄을 차례로 입력하세요.

```
/plugin marketplace add mark-1106/My-ai--friend
/plugin install my-ai-team@my-ai-team
```

업데이트할 때:
```
/plugin marketplace update my-ai-team
```

## 부서원 목록

| 부서원 | 모델 | 하는 일 | 코드 수정 |
|---|---|---|---|
| idea-maker | haiku | 유튜브·쇼츠·인스타·틱톡 콘텐츠 아이디어, 게임 아이디어 | ideas/만 |
| researcher | sonnet | 에러·버그 원인 찾기 | ❌ 안 함 |
| reviewer | sonnet | 수정 후 버그·위험 코드 확인, 심각도별 보고 | ❌ 안 함 |
| tester | haiku | 빌드·실행해서 오류 확인, 성공/실패 보고 | ❌ 안 함 |
| marketer | sonnet | 타깃, 경쟁 앱, 목표, 핵심 메시지 정리 | marketing/만 |
| sns-writer | sonnet | 인스타 문구·해시태그, 유튜브·쇼츠 대본 | marketing/만 |
| sales-writer | sonnet | 전단지, 영업 멘트, 프랜차이즈 제안서 | marketing/만 |
| store-writer | haiku | 플레이스토어 설명, 키워드, 업데이트 소개 | marketing/만 |
| game-designer | sonnet | 게임 기획서 (규칙, 밸런스, 레벨) | design/만 |
| legal-checker | sonnet | 한국 법 점검 (개인정보, 결제, 환불, 약관, 광고, 청소년·게임 등급, 저작권). 출처를 붙이고, 중요한 건 "전문가 확인 필요"로 표시 | 본부 저장소만 |
| silent-failure-hunter | sonnet | 실패했는데 성공처럼 보이는 숨은 오류 찾기 (everything-claude-code, MIT, 원본 그대로) | ❌ 안 함 |
| opensource-sanitizer | sonnet | 공개 저장소에 올리기 전 비밀 키·개인정보 유출 검사 (everything-claude-code, MIT, 원본 그대로) | ❌ 안 함 |
| game-developer | sonnet | 기획서대로 게임 코드 만들기, 버그 수정 | ✅ 함 (games/) |

마케팅 담당은 **앱 코드를 읽고 실제로 있는 기능만** 홍보하며, 결과물은 각 앱 저장소의 `marketing/` 폴더에 저장합니다.

## 함께 들어 있는 외부 플러그인

- **auto-handoff** (Alex Hillman, MIT): 대화가 너무 길어지면 요약을 쓰고 새 세션으로 자동으로 넘겨줘요. 토큰 절약용. 설치: `/plugin install auto-handoff@my-ai-team`

## 디자인 스킬

- **web-design-guidelines** (Vercel, MIT): 완성된 화면을 접근성·폼·포커스·성능 등 규칙 100개 이상으로 점검해요. "화면 점검해줘", "디자인 검사해줘"라고 하면 쓰여요.
- **hallmark** (Together AI, MIT): 홈페이지·홍보 페이지를 "AI가 만든 티 안 나게" 디자인해요. 테마 22개, 점검 규칙 60개 이상. "hallmark로 만들어줘"라고 하면 확실히 쓰여요.
- **Emil Kowalski 스킬 8개** (MIT): emil-design-eng(화면 다듬기), animate(애니메이션), choreograph(여러 요소 함께 움직이기), mobile-native(폰에서 앱처럼), gestures(스와이프·드래그), break-ui(최악의 데이터로 시험), learn-taste(사장님 디자인 취향을 규칙으로 저장), pick-ui-library(부품 고르기)
- **pixelfx** (patch.gg, MIT): 불·폭발·번개·마법 같은 픽셀 게임 효과 244개를 코드로 넣고, 새 효과도 만들어요. "폭발 효과 넣어줘"라고 하면 쓰여요.
- **karpathy-guidelines** (forrestchang, MIT): AI가 짐작하거나, 코드를 부풀리거나, 안 건드릴 곳을 고치는 실수를 막는 규칙 4개. 코드 작업 때 항상 따라요.
- **security-audit** (Cloudflare, MIT): 앱 코드에서 해킹 구멍(개인정보 노출, 로그인 우회, 비밀 키 노출 등)을 찾아 위험도와 고치는 방법을 알려 줘요. 전체 검사는 토큰을 많이 써서 출시 직전에 "보안 검사해줘"라고 할 때만 써요.
- **click-path-audit** (everything-claude-code, MIT): 버튼을 하나씩 따라가며 "따로는 되는데 같이 누르면 꼬이는" 버그를 찾아요.
- **유튜브 스킬 11개** (Jake Schincariol, MIT): yt-script(아이디어 → 대본, 첫마디 5개에 점수), yt-shorts(긴 영상에서 쇼츠로 자를 부분 고르기), yt-package(제목+썸네일 문구), yt-seo(설명란·태그), yt-plan(주간 업로드 일정), yt-comment(댓글 정리·답글), yt-edit(긴 영상 편집 목록: 끊긴 곳·군말·다시 말한 곳), yt-chapters(챕터 만들기), yt-retention(시청 기록 분석), yt-audit(채널 점검), yt-viral(잘되는 영상 순위). 글만 써 주고 영상은 만들지 않아요. 말투 파일 `~/.claude/youtube/voice.md`가 있으면 그 말투를 따라요.
- **frontend-design** (Anthropic 공식): 각 저장소 설정에서 함께 설치돼요. 뻔한 AI 디자인 대신 주제에 맞는 디자인을 만들어요.

## 아이디어팀 의견 (자동)

새 게임, 새 기능, 홍보 글처럼 **큰 작업**이 끝나면 **idea-maker가 결과물을 보고 의견을 붙여요.** (작은 수정에는 안 붙어요. "의견 줘"라고 하면 붙여요)
좋은지/아쉬운지, 더 좋아지려면 어떻게 할지, 한 걸음 더 나아간 아이디어를 알려줘요.
빼고 싶을 때는 "의견 빼줘"라고 하면 돼요. (규칙: `hooks/team-rules.md`)

## 사용 예시

```
idea-maker로 이번 주 쇼츠 아이디어 10개 내줘
researcher한테 이 에러 원인 찾아달라고 해줘
reviewer로 방금 고친 코드 검토해줘
tester로 빌드 돌려봐
marketer로 이 앱 마케팅 전략 짜고, sns-writer로 인스타 글 3개 써줘
game-designer로 점프 게임 기획서 써줘
game-developer로 그 기획서대로 게임 만들어줘
legal-checker로 이 앱 출시 전에 법에 걸리는 거 없는지 봐줘
```

## 추천 작업 순서

- 버그 수정: researcher(원인) → 수정 → reviewer(검토) → tester(실행 확인)
- 아이디어: idea-maker → (게임이면) game-designer / (영상이면) sns-writer
- 홍보: marketer(전략) → sns-writer / sales-writer / store-writer
- 게임: game-designer(기획) → game-developer(개발) → reviewer → tester → sns-writer(개발 일지 영상)
