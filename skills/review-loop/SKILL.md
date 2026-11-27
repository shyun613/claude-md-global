---
name: review-loop
description: Cross-review loop where Claude workers write code and Codex (`codex exec`, non-interactive, read-only sandbox) reviews it in detail. Repeats retrieve-review→assess→fix→re-review up to 5 rounds, terminating on VERDICT. Use when a coding task should be iterated with Codex cross-review (e.g. /review-loop <task description>).
argument-hint: "<coding task description>"
---

# review-loop

역할 분리: **구현 = `worker`, 라운드 수정 = `patcher`**, **리뷰 = Codex(`codex exec` 비대화형 스레드, read-only 샌드박스)**, **판정·지시·보고 = 너(메인 세션)**.

**사용자의 명시 지시("보내/진행/리뷰 돌려") 없이 이 스킬이 호출됐다면 즉시 중단하고 그 사실만 보고한다.**

`~/.claude/skills/review-loop/common.md` 의 **§A~§C를 읽고 시작한다**(실행 확인·프롬프트 규칙·실행 대기 회수). §D는 run/wait exit 4/5, wait exit 3 누적, 중단 시에만.

## 0. 완료 기준 (worker·patcher 공통)

- 브리프의 완료 기준·종결 조건은 **관찰 가능한 결과**로 쓴다 — 실제 진입 경로(CLI·호출부)에 어떤 입력을 주면 어떤 결과가 나와야 하는지. 테스트 개수·PASS 수는 완료 기준이 아니다.
- Advisor 는 브리프에 **수정 범위 파일을 열거**한다. 열거 전에 영향 경로(호출부·옵션 분기·문서 예시·기존 테스트)를 Advisor 가 조사한다. 수정 범위는 좁게, **조사 범위는 제한하지 않는다.**
- 종결 조건은 **원래 요구(브리프 계약)와 리뷰의 실패 조건에 대조**해 쓴다. 원래 요구를 약화하는 변경(실패를 다른 상태로 재분류 등)은 해결이 아니다. 구현 대안은 Advisor 가 고르되, 수용 기준 완화나 사용자 확정 설계 변경이 필요하면 사용자 결정으로 올린다.
- **인수**: worker/patcher 보고를 받으면 Advisor 가 항목별로 종결 조건 성립을 **항목에 적합한 정적 검토 또는 실행 검증**으로 직접 확인하고(실행 동작에 관한 지적은 실제 진입 경로 기준) `evidence` 에 **방법과 결과**를 쓴다(예: "`label_raster` CLI 를 `--cells` 없이 진입 → 범위 오류로 중단, 로더 미호출·캐시 불변 확인"). "pytest 통과"·"diff 확인"만 적힌 것은 증거가 아니다. `evidence` 가 없는 항목은 리뷰 프롬프트에 "해결"로 쓰지 않는다. 검증 불가·이견 항목은 막지 말고 검증 한계 또는 반박 근거를 적어 전달한다. 첫 리뷰 전 worker 인수의 완료 기준·확인 근거는 worker 브리프의 항목별 인수 기록에 남기고, 상태 파일에는 그 경로를 `worker_acceptance` 로 기록한다.
- **인수 범위**: 변경한 계약마다 직전 반례의 기대 결과와 문서 순서의 정상 동작을 함께 확인한다. 저장·claim 처럼 부작용이 있는 변경은 비공식 실행·실패 직후의 기존 공식 산출물 보존과 재시도까지 본다. 프로젝트 필수 CPU 회귀와 영향받는 격리 회귀의 결과(또는 검증 한계)를 `evidence` 에 적는다.
- **계약 승계**: 루프 종료 시 다음 작업에도 적용될 계약(예: "비공식 판독 직후에도 공식 파일 바이트 보존")을 프로젝트 인수인계 문서에 중복 없이 한 줄로 남기고, 다음 관련 worker 브리프의 `done_when` 과 r1 작업 맥락에 옮긴다.
- auditor 는 다음 경우에 Advisor 판단으로 선택 투입한다: 여러 모듈의 계약을 함께 바꿈 · 재개/동시성/좌표계처럼 오류가 조용히 누적됨 · Advisor 검증 후에도 중요한 불확실성이 남음. auditor 는 Advisor 인수 검증을 대신하지 않는다.

## 1. 코딩 (worker)

작업을 분해해 `worker` 들에게 구현을 지시하고 빌드/테스트로 검증한다. worker 브리프에는 §3 의 판정 기준 단락(지원 진입점·운영 순서·보장 범위)을 그대로 넣는다. 검증 전에 리뷰를 요청하지 마라 — 컴파일도 안 되는 코드를 보내는 건 라운드 낭비다 (총 5라운드).
## 2. 상태 파일·스냅샷

- 상태 파일: `$CLAUDE_JOB_DIR/tmp/review_loop_state.json` (변수 없으면 `/tmp/review-loop-<리포 디렉터리명>/state.json`). 라운드별 `tree`·`verdict`·`issues` 저장. `issues` 항목 = `{id, sev, file, line, msg(리뷰 원문), parent, out_of_scope, contract, done_when, status, evidence}`. `id` 는 `R1-M3` 식 고정 ID로 라운드가 바뀌어도 유지, `parent` 는 파생된 이전 이슈 ID, `contract` 는 원래 계약 포인터(브리프 §·spec 행), `status` ∈ {open, patched, verified, rebutted, deferred}. `verified` 는 Advisor 가 `evidence` 를 쓴 뒤에만. 동일 미해결은 기존 ID 유지, 수정으로 생긴 별도 결함은 새 ID 와 `parent` 부여. 라운드 1 전 worker 인수 기록 경로는 `worker_acceptance`. 루프 스레드 `thread_id`(라운드 1 `run` 의 `result.json`)를 최상위에, 라운드별 `run_dir` 를 `rounds[]` 에 기록한다.
- 라운드 r 리뷰 요청 **직전에** `$BRIDGE snapshot --cwd <리포 절대경로>` → `tree` 를 `tree_r` 로 기록. (임시 인덱스만 — 워킹 트리·인덱스 무변경)

## 3. 리뷰 요청 (라운드 r/5)

프롬프트 임시 파일 템플릿:

```
[코드 리뷰 요청 — round {r}/5]

## 절대 규칙
{common.md §B 절대 규칙 1~5}

## 작업 맥락
{목표 요약. 리포 절대경로와 브랜치/커밋}

## 변경 사항
{r=1: 전체 변경(워킹 트리 vs <base>) — git diff --stat 또는 변경 파일 목록}
{r>=2: 델타 = `git diff <tree_{r-1}> <tree_r>` (이 리포에서 직접 실행 가능). 전체 맥락은 워킹 트리에서 읽어라.}

## 리뷰 요청
관점: 정확성(버그), 엣지 케이스, 설계 문제, 테스트 커버리지, 성능.
## 판정 기준 (r1 에서 고정)
{지원 진입점·옵션·운영 순서 — 최초 실행·재사용·기술 실패 후 재시도, 소비자 자체의 입력 검증 계약 포함}
- critical = 복구할 수 없는 계약 위반. major = 위 지원 경로에서 공식 결과·모집단·학습 입력이 달라지거나 지원 동작이 막힘. 차단 지적마다 계약 근거와 "진입점 → 필요한 상태 → 관찰되는 위반" 을 코드 또는 저장된 증거로 한 문장에 적어라.
- 같은 원인·같은 수정으로 닫히는 사례는 한 지적에 모아 영향 위치를 함께 적어라. 같은 parent 라도 별도 수정이 필요하거나 독립된 실패가 남으면 구분하라.
- 운영 결과로 이어지는 경로나 독립 검증 계약이 없는 가정, 이미 막힌 입력의 추가 방어는 minor 한 줄로 적어라.

{r>=2: 델타를 먼저 리뷰하라. 델타와 이전 지적 재검증에서 critical/major가 하나도 안 남으면, APPROVED를 내기 전에 전체 변경(워킹 트리 vs <base>)을 한 번 더 훑고 그 결과로 VERDICT를 정하라. 지적이 남으면 전체 훑기 없이 NEEDS_CHANGES로 끝내라.}

{r>=2: ## 이전 라운드 지적과 조치 내역 — 상태 파일 `issues` 에서 이슈별 "ID · 변경 위치 · 해결 근거(evidence) 또는 반박 근거·검증 한계" 로 생성. 각 항목이 해결됐는지 재확인하고, 반박 항목은 근거가 타당한지 판단하라. 재지적이 이전 이슈에서 파생됐으면 그 ID 를 `parent` 로 달고, 범위 밖 설계 제안이면 `out_of_scope: true` 로 표시하라. 늦게 발견한 기존 결함은 범위 안이면 발견 시점과 무관하게 심각도 그대로 매긴다.}

## 출력 형식
{common.md §B 출력 형식 6~9}
- 최종 응답은 스키마대로 JSON 하나만 낸다(브리지 `--schema`): {"verdict":"APPROVED|NEEDS_CHANGES","critical":true|false,"issues":[{"sev","file","line","msg","parent","out_of_scope"}],"review":"리뷰 전문(markdown)"}. `review` 에 지적별 상세·권장 수정·이전 항목 재확인 결과를 쓴다. `issues` 는 `review` 의 지적과 1:1.
- APPROVED 는 critical/major 지적이 하나도 없을 때만(범위 밖 설계 제안 `out_of_scope` 는 집계에서 제외).
```

실행·대기·회수는 §C(`--schema review_schema.json` 필수, 라운드 2 이상은 `--thread`).

r≥2 프롬프트는 이 템플릿을 델타와 상태 파일의 조치·증거·반박·한계로만 채운다. 전송 전 직전 차단 지적마다 상태 파일 ID·처리가 대응하는지 대조하고, 새 탐색 지시("특히 X 도 보라")나 새 설계 요구는 덧붙이지 않는다 — 새 요구는 별도 설계 결정으로 분리한다.

## 4. 판정·수정 (patcher)

- `last.md` JSON 의 `verdict` 로 판정한다. `issues` 가 비었는데 `review` 본문에 critical/major 서술이 있으면 보수적으로 **NEEDS_CHANGES**.
- `issues` 를 상태 파일에 저장(고정 ID 부여·`contract` 기입)하고, 각 지적을 직접 코드로 검증해라 — Codex도 틀린다. 타당하면 `done_when` 을 §0 규칙으로 쓴다.
- 범위 밖 설계 제안(`out_of_scope`)은 별도 보고하며 VERDICT·수정 대상·종료 시 잔존 결함 집계에서 제외한다. 범위 여부는 Advisor 가 원래 작업 계약과 대조해 최종 판단한다(Codex 표시는 참고).
- **재판단**: 수정 후 같은 `done_when` 이 다시 깨지거나 독립된 두 지점이 같은 결정을 중복하면, 다음 patcher 브리프 전에 Advisor 가 그 값의 쓰기부터 최종 소비까지 대조하고 (a) 공통 수정 → `worker` (b) 기존 운영 계약으로 반박(근거 기록) (c) 보장 축소 → 사용자 결정 중 하나를 고른다.
- **APPROVED** → 성공 종료·최종 보고.
- **NEEDS_CHANGES** → 타당하고 범위 안인 항목만 `patcher` 브리프로 넘긴다. 브리프에는 이슈별 `done_when` 과 수정 범위 파일을 적는다(§0). 한 지적이 드러낸 **결함 부류**(예: 레코드 의미가 바뀌면 버전 문자열 갱신, 빌드 분기를 고쳤으면 재개 분기도)는 같은 브리프의 다른 항목과 범위 안 다른 분기에 횡단 적용해 `done_when` 에 쓴다 — 인용 줄 하나만 종결 조건으로 삼지 않는다. 항목별 반영/반박/보류/미완과 근거를 보고받는다. patcher 가 "후속"으로 남긴 항목은 다음 라운드 전에 Advisor 가 직접 미완(범위 안 필수)·반박(근거)·범위 밖(별도 보고)으로 확정한다. **미완**이 원래 작업 범위 안의 필수 변경이면 Advisor 가 수정 브리프의 파일 범위를 보완해 재지시하고 인수한 뒤에만 라운드를 올린다. 수정 결과는 §0 인수로 항목별 `evidence` 를 쓴 뒤 → 라운드 +1 하고 2로.

## 5. 종료 조건

1. **APPROVED** → 성공 종료.
2. **5라운드 도달**: 6번째 리뷰 요청은 절대 보내지 않는다.
   - 5번째에 critical 또는 major 가 남아 있으면(이전 지적 미해결·새 지적 불문) → **미승인 종료, 중단 절차 (common.md §D)**. 한도 뒤 추가 수정을 했더라도 재리뷰하지 않았으면 승인된 것으로 보고하지 않는다 — 최종 보고에 잔존 지적과 리뷰 이후 수정 여부를 그대로 적는다. 재개는 사용자 결정이며, 재개하면 마지막 검토 트리·미결 ID·검증 한계를 승계해 새 루프를 r1 부터 시작한다(r6 아님).
   - minor 만 남았으면 → `patcher` 로 반영·§0 인수 후 "리뷰 한도 도달, minor 반영 후 종료"로 마무리.
