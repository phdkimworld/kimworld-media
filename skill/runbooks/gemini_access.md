# 제미나이(Gemini) API 접근 지침 — 모든 세션·에이전트 공통 (2026-12-11 운영자 "제미나이 api 접근 지침")

키 공통 원칙은 `api_keys.md`, Anthropic 크레딧과 공용 통로 전체는 `api.md`가 기준이다. 이 문서는 제미나이만 다룬다. **키 값은 어디에도 적지 않는다.**

## 0. 한눈에
- 키: 사이트 저장소(`phdkimworld/kimworld-site`) GitHub Secrets **`GEMINI_API_KEY`** 하나. 결제를 연결하지 않은 Google 프로젝트의 **무료 등급 키**다. 운영자 지시(12-02): "무료 쿼터만 써".
- 세션 컨테이너에는 키가 없다. 세션이 `generativelanguage.googleapis.com`을 직접 부르지 않는다. 키를 받거나 `request_credential`로 넣으려 하지 않는다.
- 부르는 길은 사이트 저장소 워크플로뿐이다. 코드는 `scripts/llm.py`의 `tier="gemini"`(`_ask_gemini`)이다.
- 모델 이름은 코드 기본값(`GEMINI_MODEL`, 지금 flash 계열)에만 둔다. 공개 글·커밋 메시지에 모델 이름을 쓰지 않는다.
- 비용은 0으로 기록된다(무료 등급). 대신 **무료 한도(분·하루 요청 수)**가 있어 429(`quota`)가 날 수 있다.

## 1. 지금 제미나이를 쓰는 곳
| 워크플로 | 하는 일 | 제미나이 실패 시 |
|---|---|---|
| `judge.yml` | 주식 리포트 발행 전 심사 | 넘기지 않음(`GEMINI_FALLBACK=""`) → 심사 건너뜀, 발행은 막지 않음 |
| `extract.yml` | 공시·IR → 숫자 표 JSON | 넘기지 않음 → `quota`·`error`로 끝, 세션이 직접 |
| `llm-task.yml` (`tier: gemini`) | 다른 세션 공용 범용 작업 | **Claude 상위 모델(top)로 한 번 넘김 → 비용이 생김**(shared 예산에서 빠짐) |

## 2. 세션이 쓰는 법 (공용 통로 llm-task.yml)
```bash
gh api -X POST repos/phdkimworld/kimworld-site/actions/workflows/llm-task.yml/dispatches -f ref=main \
  -f "inputs[task]=hw-tag-sort" -f "inputs[tier]=gemini" -f "inputs[caller]=healthworld" \
  -f "inputs[max_tokens]=1500" -f "inputs[prompt]=…(4,000자 이하)"
# 긴 프롬프트·JSON 답: llm-tasks/<task>.md (+ llm-tasks/<task>.schema.json, 모든 object에 additionalProperties:false)를 main에 커밋하고
#   -f "inputs[prompt_path]=llm-tasks/<task>.md" -f "inputs[schema_path]=llm-tasks/<task>.schema.json"
RID=$(gh api "repos/phdkimworld/kimworld-site/actions/workflows/llm-task.yml/runs?per_page=1" -q '.workflow_runs[0].id')
# 1~3분 뒤 한 번: git pull 뒤
jq -r '.status,.model,.error' social/llm/tasks/<task>-$RID.json
```
- `gh workflow run`은 GraphQL이라 실패한다. 위처럼 REST로만 부른다.
- 결과 `.error`에 `(Gemini quota … → top)`이 있으면 제미나이 한도에 걸려 Claude로 처리된 것이다. 다음 요청은 시간을 두고 한다.
- 처음 쓰는 형식은 `-f "inputs[dry]=1"`로 먼저 돌린다(모의 응답, 커밋 없음).
- 하루 상한은 공용 통로 공통(shared 하루 20회, 모든 세션 합)이다. 제미나이를 골라도 이 횟수에 들어간다.

## 3. 무엇을 제미나이에 맡기나
- 맡긴다: 규칙 검사로 거를 수 있는 기계적 일 — 분류, 태그 나누기, 긴 원문에서 정해진 항목 뽑기, 형식 맞춘 초안, 심사 의견.
- 맡기지 않는다: 숫자·사실의 최종 판단(결과 숫자는 원문 grep·PubMed 초록으로 세션이 직접 확인), 공개 게시물 최종본, 댓글 직접 답, 의료 판단.
- 건강월드 Threads 글 초안(`hw-thstory`)은 지금처럼 `tier: top`을 쓴다. 제미나이로 바꾸려면 운영자 승인 후.

## 4. 보내면 안 되는 것
- 비밀값(키·토큰·비밀번호 — 모양이 보이면 워크플로가 `refused`로 막는다).
- 개인정보(실명·이메일·전화·주민번호·환자·고객 기록·운영자 신상·종목 보유), 댓글 원문의 아이디.
- 공개 전 수익 숫자, 남의 유료 리포트 원문.
- 무료 등급은 Google이 입력을 제품 개선에 쓸 수 있다. 위 항목은 더더욱 보내지 않는다. 결과는 공개 저장소에 커밋된다.

## 5. 막혔을 때
| 결과 | 뜻 | 할 일 |
|---|---|---|
| `quota` (429) | 무료 한도 | 기다렸다 다시(짧은 간격 반복 금지). 급하면 세션이 직접 |
| `bad_key` (401·403) | 키가 없거나 막힘 | 운영자에게 "막힘: GEMINI_API_KEY 거절" 한 줄. 다른 키로 우회 금지 |
| `no_key` | Secrets에 키 없음 | 운영자에게 이름만 보고 |
| `refusal`·빈 답 | 안전 필터 | 프롬프트를 고쳐 한 번만 다시, 안 되면 세션이 직접 |
| `error` "JSON 형식 아님" | 스키마 어긋남 | max_tokens를 올리거나 스키마를 단순하게 |

## 6. 하지 않는 것
- 결제 연결·유료 등급 전환·키 재발급(운영자 몫). 무료 한도를 넘기려고 다른 Google 키·프로젝트를 쓰기.
- 세션에서 제미나이를 직접 부르는 스크립트 만들기, 키를 환경 변수·파일에 두기.
- `GEMINI_FALLBACK`·예산 숫자를 운영자 지시 없이 바꾸기.
