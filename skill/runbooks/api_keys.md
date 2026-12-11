# API 키 접근 지침 — 모든 세션·에이전트 공통 (2026-12-11 운영자 "api 키 접근 지침 작성")

키를 어디에 두고, 세션이 어떻게 키 없이 API를 쓰고, 막히면 무엇을 하는지 한 장에 모은 문서다. 채널별 세부는 `channel_access.md`, 광고·제휴는 `ads_access.md`, Anthropic 크레딧은 `api.md`(전문은 사이트 `docs/LLM_ACCESS.md`), 제미나이는 `gemini_access.md`가 기준이다. **키 값은 이 문서·채팅·커밋·로그·파일 어디에도 적지 않는다.** 여기에는 이름과 위치만 적는다.

## 0. 원칙 다섯 줄
1. **세션은 키를 갖지 않는다.** 키는 GitHub Actions 비밀값(주로 사이트 저장소 `phdkimworld/kimworld-site`)에만 있다. 세션 셸에 키가 없는 것이 정상이다(`키 없음`·`no_key`는 고장이 아니다).
2. **API는 워크플로를 실행해서 쓴다.** `gh api -X POST repos/phdkimworld/kimworld-site/actions/workflows/<파일>/dispatches -f ref=main -f "inputs[이름]=값"`(REST만, `gh workflow run`은 GraphQL이라 실패). 결과는 저장소 파일·실행 주석·비공개 ops-data로 받는다.
3. **키를 옮기지 않는다.** 다른 저장소·맥·클라우드 환경 변수·채팅으로 복사, 봉인 전달, 로그로 새게 하는 일 모두 금지(세션 권한 검사에서도 거부된다). 예외는 `channel_access.md` 1장의 유튜브 `YT_*` 세 곳 동기화뿐이고, 그것도 `yt-secrets-sync.yml`로 평문이 세션 밖에 나가지 않게 한다.
4. **출력하지 않는다.** 워크플로는 값을 `::add-mask::` 하고, 도구는 오류 종류와 짧은 메시지만 남긴다. 사이트 저장소는 공개라 Actions 로그·주석에 키·개인정보·수익 숫자를 남기지 않는다. 비공개 결과는 `phdkimworld/kimworld` 브랜치 `ops-data`로만.
5. **401·403·`invalid_grant`·`no_credit`는 우회하지 않는다.** 다른 키·계정·워크플로로 돌려 쓰지 말고, "막힘: <채널> <오류 종류> — <필요한 일>" 한 줄을 운영자에게 보고한다.

## 1. 키 목록 (이름 → 쓰는 곳 → 만료) — 모두 사이트 저장소 Secrets
| 묶음 | 비밀값 이름 | 쓰는 워크플로 | 만료·갱신 | 세부 |
|---|---|---|---|---|
| Cloudflare 워커·D1 | `CLOUDFLARE_API_TOKEN`·`CLOUDFLARE_ACCOUNT_ID` | api.yml(배포·마이그레이션), d1-query.yml(읽기) | 운영자 발급 | 스킬 kimworld-cloudflare |
| 워커 관리 API | `KIMWORLD_ADMIN_TOKEN` | analytics-report·api·coupang-stats·weekly-ai | 없음 | Actions 안에서만 |
| 비공개 기록 push | `OPS_PUSH_TOKEN` | analytics-report·ad-report·coupang-*·d1-query·yt-analytics | 운영자 PAT 만료일 | ops-data |
| 비밀값 자동 갱신 | `GH_SECRETS_PAT` | token-refresh.yml | 운영자 PAT 만료일(만료되면 Threads·인스타 갱신 멈춤) | channel_access 7장 |
| LLM | `ANTHROPIC_API_KEY`·`GEMINI_API_KEY` | llm-task·judge·extract·sns-draft·blogger-draft·comment-ai·weekly-ai·health-comments·threads-health-inbox·anthropic-check | 크레딧·월 예산(제미나이는 무료 등급 한도) | api.md · gemini_access.md |
| 유튜브(주식) | `YT_CLIENT_ID`·`YT_CLIENT_SECRET`·`YT_REFRESH_TOKEN` (+미디어 Secrets·제작 클라우드 환경) | yt-desc·yt-shop·comment-ai·yt-analytics | 갱신 토큰(동의 화면 '테스트'면 7일) | channel_access 1~6장 |
| 유튜브(건강월드) | `HEALTH_YT_CLIENT_ID`·`HEALTH_YT_CLIENT_SECRET`·`HEALTH_YT_REFRESH_TOKEN` | health-yt-run·health-yt-check·health-comments·health-search | 같음 | healthworld-ops STATUS '키 경로' |
| Threads | `THREADS_ACCESS_TOKEN`·`THREADS_USER_ID`·`THREADS_APP_SECRET`, 두 번째 계정 `DRKIM_THREADS_ACCESS_TOKEN` | social·social-comments·threads-drkim·threads-health-post·threads-connect | 60일 → token-refresh.yml(매달 1·15일) | channel_access 7장 |
| 인스타 | `IG_ACCESS_TOKEN`·`IG_USER_ID`, 건강 `HEALTH_IG_ACCESS_TOKEN`·`HEALTH_IG_USER_ID`·`HEALTH_IG_APP_SECRET` | social·ig-reels·ig-health-cards·health-comments·social-metrics | 60일 → token-refresh.yml | channel_access 7·7-2장 |
| 페이스북 페이지 | `FB_PAGE_TOKEN`·`FB_PAGE_ID` | social·social-comments·comment-ai | 만료 없음(시스템 사용자) | channel_access 7장 |
| 블로거 | `BLOGGER_REFRESH_TOKEN`·`BLOGGER_CLIENT_SECRET`·`GOOGLE_CLIENT_ID`·`GOOGLE_CLIENT_SECRET`, 건강 `HEALTH_BLOGGER_REFRESH_TOKEN` | blogger·blogger-health | Google 갱신 토큰 | channel_access 8장 |
| 텔레그램 | `TELEGRAM_BOT_TOKEN` | telegram.yml | BotFather 폐기 전까지 | channel_access 9장 |
| 쿠팡 파트너스 | `COUPANG_ACCESS_KEY`·`COUPANG_SECRET_KEY` | coupang-stats·coupang-search·coupang-deeplink·mall | 운영자 발급 | ads_access |
| 애드핏 | `ADFIT_INGEST_KEY`·`ADFIT_SIGN_SEED` | api.yml(워커에 넣음) | 없음 | ads_access |
| 로그인(네이버·카카오) | `NAVER_CLIENT_ID`·`NAVER_CLIENT_SECRET`·`KAKAO_REST_KEY`·`KAKAO_CLIENT_SECRET` | api.yml(워커에 넣음) | 없음 | 워커 OAuth |

새 키가 생기면 이 표에 한 줄(이름·워크플로·만료)을 더한다. 표에 없는 키를 세션이 찾아 쓰지 않는다.

## 2. 키가 필요 없는 것·따로 붙은 것
- **PubMed(eutils.ncbi.nlm.nih.gov)**: 키 없이 세션에서 바로(초당 3회 이하). 키를 받으려 하지 않는다.
- **공개 페이지 확인**: 세션은 drkimworld.com 계열에 닿지 않는다(403). `live-check.yml`을 dispatch한다.
- **MCP 커넥터(vidIQ·Metricool·Google Drive·Gmail 등)**: 인증은 claude.ai 커넥터 설정에 있다. 세션이 토큰을 다루지 않는다. 끊기면 운영자에게 "커넥터 다시 연결" 한 줄.
- **GitHub**: 세션의 `gh`(REST)가 저장소 권한을 갖는다. 저장소가 없으면 `add_repo`(미리 curl로 확인하지 않는다). PAT를 만들거나 받지 않는다.

## 3. 새 API가 필요할 때 (순서대로)
1. 위 표에 이미 있는 키로 되는 일이면 그 워크플로를 쓰거나, 같은 저장소에 `workflow_dispatch` 워크플로를 새로 만든다(비밀값은 `env:`로만 넣고 출력 금지, 결과는 파일·주석·ops-data).
2. 새 키가 필요하면 **운영자가** 발급해서 사이트 저장소 Settings → Secrets에 넣는다. 세션은 "필요한 비밀값 이름·용도·권한 범위·쓸 워크플로"만 보고한다. 값을 채팅에 붙여 달라고 하지 않는다.
3. 세션 컨테이너 안에서 꼭 HTTPS로 불러야 하는 외부 API(워크플로로 못 하는 경우)만 클라우드 세션의 `request_credential`(보안 입력 양식, 값은 세션에 보이지 않고 프록시가 그 호스트에만 넣음)을 쓴다. 이 경우도 환경 변수·설정 스크립트에 키를 적지 않는다.
4. 운영자가 승인한 범위만 쓴다. 공개 콘텐츠를 바꾸는 통로는 먼저 plan·미리보기로 확인한다.

## 4. 막혔을 때
| 증상 | 뜻 | 할 일 |
|---|---|---|
| `키 없음`·`no_key` (세션 셸) | 정상 | 워크플로로 실행 |
| `… 비밀값 없음` (워크플로) | 사이트 Secrets에 그 이름이 없음 | 운영자에게 이름만 보고 |
| 401·403·`invalid_grant` | 토큰 만료·권한 부족 | channel_access 해당 장의 재발급 순서를 운영자에게, 우회 금지 |
| `no_credit`·`budget`·`daily_cap` | LLM 크레딧·예산·하루 상한 | 세션이 직접 처리, 예산 숫자 고치지 않음 |
| dispatch 404·403 | 워크플로가 main에 없음·push 권한 없음 | `add_repo` access push, 그래도 막히면 보고 |
| 프록시 `Host not in allowlist` | 세션 네트워크가 그 호스트를 막음 | 워크플로로 돌리거나 운영자에게 호스트 허용 요청 |

## 5. 하지 않는 것 (요약)
- 키·토큰·비밀번호를 출력·복사·커밋·채팅에 붙이기, 사용자에게 값을 달라고 하기(운영자 "키는 저에게 보여 주지 마세요").
- 공개 저장소·Actions 로그·커밋 메시지에 키·수익 숫자·개인정보 남기기.
- 막힌 권한을 다른 키·계정·새 워크플로로 우회하기.
- 키 발급·권한 확장·결제·계정 설정을 세션이 하려 하기(운영자 몫).
