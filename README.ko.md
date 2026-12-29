<p align="right">
  <a href="./README.md">English</a> | <strong>한국어</strong> | <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="sdd-impl" width="240">
  </picture>
</p>

<p align="center">
  Claude Code의 성능을 끝까지 끌어내는 얇은 층
</p>

작성한 스펙을 머지된 PR로 바꾸는 Claude Code 플러그인입니다. task·prompt 쌍을 쓰면 한 세션이 코드를 읽고 계획을 세운 뒤, 리뷰어가 한 번에 읽을 수 있는 PR 조각으로 나눠 git worktree에서 조각 하나를 구현합니다. 컨텍스트를 새로 시작한 두 번째 세션이 계획, diff, 캐시를 끈 빌드로 다시 확인한 다음에야 이슈와 PR을 엽니다. 큐는 여러 작업을 이어서 무인으로 돌립니다.

## 기획 의도와 실측 결과

코딩 에이전트에게 긴 일을 맡기면 사람이 세션마다 결과를 확인하고 다음 일을 시켜야 합니다. sdd-impl은 사람이 스펙을 써 두면 자리를 비운 동안에도 구현, 검증, PR이 이어지게 하려고 만들었습니다.

> [!NOTE]
> **제1 원칙: 모델 공급사의 코딩 에이전트 하니스 성능을 최대로 끌어내고, 하니스가 발전하는 만큼 그대로 덕을 본다.**
> sdd-impl은 에이전트의 일을 대신하지 않습니다. 설계, 구현, 테스트는 Claude Code의 메인 루프가 직접 하고, 읽기는 필요할 때만 나눠 맡깁니다. 역할별 서브에이전트를 두지 않고, 모델과 effort도 고정하지 않습니다. 플러그인은 에이전트에게 무엇을 언제 넘길지만 정하므로, 모델과 하니스가 새로 나올 때마다 그 개선이 그대로 이어집니다.

| 해결하려는 문제 | sdd-impl이 하는 일 | 실측으로 확인한 결과 |
|---|---|---|
| 세션이 끝날 때마다 사람이 다음 일을 시켜야 한다 | **무인 큐**: 세션이 남긴 결과 한 줄(`AUTO_RESULT`)을 보고 다음 조각이나 다음 task로 넘어간다. 멈추면 이유를 남긴다 | 전신 기록에서 세션이 끝난 지점 1,563곳 중 1,269곳(81%)을 자동으로 넘어갔다. sdd-impl의 큐는 앞의 task 두 개가 멈춘 뒤에도 독립된 task를 실행해 머지했다 |
| 변경이 크면 한 번에 다루기 어렵다 | **작업 분할**: 코드를 읽은 뒤 리뷰 예산(`review_budget`)에 맞춰 PR 경계를 정한다. 조각마다 브랜치, worktree, PR이 하나씩이다 | 작은 시험 task 2개를 나눴을 때 조각의 실제 크기는 예상의 1.06배(중앙값)였고, 가장 큰 차이는 1.45배였다 |
| 구현한 세션이 다 됐다고 해도 결함이 남는다 | **새 세션의 재확인**: 구현 세션과 컨텍스트를 나누지 않는 세션이 다시 확인한다. 이슈와 PR은 이 세션만 열 수 있다 | 전신 기록에서 구현을 마친 565건 중 71건(13%)의 결함을 PR을 열기 전에 찾았다. sdd-impl의 검증 세션은 확인하고 넘긴 동작 문제 5건(PR 3개)을 모두 PR 본문에 적었다 |
| 스펙이 모호하면 에이전트가 추측해서 구현한다 | **task·prompt 쌍**: 목표, 수용 기준, 먼저 읽을 곳, 추천안이 붙은 질문, 이미 정한 결정을 세션에 넘긴다 | 모호한 시험 task에서는 멈췄고, 추천안을 적은 같은 task는 머지까지 마쳤다 |
| 무인 실행이 위험한 변경을 머지할 수 있다 | **머지 관문**: 필수 검사, 민감한 경로, 검증한 커밋을 모두 확인한 뒤에만 머지한다 | 머지 관문을 포함한 큐 시험 58개가 모두 통과했다. 실제 큐는 `.github/`를 바꾼 PR의 자동 머지를 거부했다 |

"전신 기록"은 sdd-impl의 바탕이 된 비공개 파이프라인이 2026년 11월부터 남긴 실행 기록입니다. 이 기록에서 무엇이 결함인지는 AI 모델이 판정했습니다. 나머지는 2026년 12월에 sdd-impl v0.1.7과 v0.1.10에 들어간 코드를 실행한 결과입니다.

## 동작 방식

```mermaid
flowchart TD
  I["/sdd-impl:init<br/>.sdd-impl/config.json"] --> S["/sdd-impl:spec<br/>task + prompt"]
  S --> P["/sdd-impl:impl<br/>계획 + 조각"]
  P --> A{{"계획 승인<br/>(한 번)"}}
  A --> W["조각 하나 구현<br/>worktree에서<br/>시험, push, 초안"]
  W --> V["/sdd-impl:validate<br/>새 세션<br/>게이트 5개"]
  V -->|VALID| PR["이슈 + PR"]
  V -->|INVALID 또는 불확실| R["근거 보고<br/>제출하지 않음"]
  PR --> M["머지<br/>manual 또는 auto"]
  M -->|조각이 남음| W
```

| 단계 | 명령 | 하는 일 |
|---|---|---|
| 0 | `/sdd-impl:init` | 저장소의 빌드 파일, CI, 기여 문서를 읽고 `.sdd-impl/config.json` 초안을 씁니다(승인 뒤 저장) |
| 1 | `/sdd-impl:spec <설계 문서 \| issue=#N \| 설명>` | task·prompt 쌍을 씁니다. 수용 기준, 제약, 추천안이 붙은 질문이 들어갑니다 |
| 2 | `/sdd-impl:impl task=01` | 계획과 조각을 한 번에 승인받고, 조각 하나를 worktree에서 구현해 push한 뒤 이슈·PR 초안을 남깁니다 |
| 3 | 새 세션에서 `/sdd-impl:validate <run 폴더>` | 게이트 5개를 거쳐 이슈와 PR을 엽니다 |
| 4 | `/sdd-impl:queue 01 02+03` 또는 터미널에서 `sdd-impl-queue 01 02+03` | 2 → 3 → 머지를 task마다 무인으로 반복합니다 |

`/sdd-impl:verify`는 `verify.enabled`가 켜져 있을 때 impl과 validate가 부릅니다. 격리된 로컬 스택을 띄우고, 바뀐 흐름을 브라우저나 요청으로 확인하고, e2e 명령을 돌린 뒤 결과와 상관없이 스택을 내립니다. 다른 스택이 잠금이나 포트를 쓰고 있으면 기다렸다가(`verify.wait_min`, 기본 30분) 그래도 안 되면 확인을 건너뜁니다. 건너뛴 사실은 PR과 큐의 `summary.log`에 남습니다. `verify.required`를 true로 두면 `merge=auto`에서도 그런 PR은 사람에게 남깁니다.

<details>
<summary>조각의 상태</summary>

상태는 plan의 조각 표 하나뿐입니다. 다음 실행이 이 표를 읽고 `gh`로 PR 상태를 갱신하므로, 앞 조각이 기본 브랜치에 들어가기 전에는 다음 조각을 시작하지 않습니다.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> planned
  planned --> pushed: impl이 브랜치를 push하고 초안을 씀
  pushed --> submitted: validate가 게이트를 통과하고 PR을 엶
  submitted --> merged: 사람이나 큐가 머지
  submitted --> closed: 머지 없이 닫힘
  merged --> [*]
```

조각은 리뷰어가 따로 판단할 수 있는 수용 기준 묶음 단위로 자릅니다. 조각마다 예상 제품 코드 줄 수는 `plan_prod_lines`(기본 320) 안에 둡니다. 실측이 예상보다 1.25배쯤 커지는 몫을 미리 뺀 값입니다. 실측이 `hard_prod_lines`(500)를 넘으면 세션이 멈춥니다.

</details>

<details>
<summary>검증 게이트</summary>

검증 세션을 따로 두는 이유는 구현한 쪽의 확신을 물려받지 않기 위해서입니다. 초안의 주장을 diff와 빌드로만 확인하고, 근거가 있을 때만 실패로 판정합니다.

```mermaid
flowchart TD
  A["A. 대상 확정<br/>브랜치, 커밋, push"] --> B1["B1. 초안 vs 계획 vs diff<br/>모든 기준에 구현과 시험"]
  B1 --> B2["B2. 브랜치 정합<br/>.sdd-impl/ 파일 없음, 뒤처짐"]
  B2 --> B3["B3. 빌드 실증<br/>캐시 끔, 적힌 시험이 실제로 돎"]
  B3 --> B4["B4. 제출 형식<br/>제목, 빈칸, 분량"]
  B4 --> B5["B5. /code-review + 비밀값 검사"]
  B5 --> D{판정}
  D -->|VALID| C["C. 뒤처졌으면 rebase<br/>이슈 + PR 열기"]
  D -->|INVALID| X["결함 보고<br/>브랜치와 초안은 그대로"]
  D -->|불확실| H["사람에게 묻기<br/>task는 멈춤"]
```

코드 리뷰에서 확인된 버그는 요구사항을 어기거나, 데이터나 접근 권한을 해치거나, 평소 사용에서 생길 때 PR을 막습니다. 확인됐지만 막지 않는 버그는 PR 본문의 "Known limits"에 적습니다. 고친 뒤 다시 검증할 때는, 고치기 전부터 있던 버그라면 데이터나 접근 권한을 해치거나 완료 조건의 기본 경우가 실패할 때만 막습니다.

포트 사용 중, Docker나 도구 없음, 시간 초과는 결함이 아니라 환경입니다. 이때 판정은 불확실이고, 통과로 꾸미지 않습니다.

</details>

## 무인 큐

```mermaid
sequenceDiagram
  participant Q as sdd-impl-queue
  participant I as 구현 세션
  participant V as 검증 세션
  participant G as GitHub
  Q->>I: claude -p "/sdd-impl:impl task=NN" + 무인 규칙
  I->>G: 조각 브랜치 push
  I-->>Q: AUTO_RESULT: ok run={dir} slices_left={n}
  Q->>V: claude -p "/sdd-impl:validate {dir}"
  V->>G: 이슈 + PR 열기
  V-->>Q: AUTO_RESULT: ok pr={number} head={sha}
  Q->>G: 이번 run의 PR인가? (head 브랜치, base, 작성자)
  alt queue.merge = auto
    Q->>G: 검사를 기다려 확인한 head에 고정해 머지
  else queue.merge = manual
    Q->>G: 사람이 머지할 때까지 확인
  end
  Q->>Q: 다음 조각, 그다음 task
```

- 세션마다 [unattended-rules.md](plugins/sdd-impl/config/unattended-rules.md)를 `--append-system-prompt`로 붙입니다. 스킬이 사람에게 묻는 자리는 모두 "추천안 채택" 아니면 "정지"로 바뀝니다.
- 금지 도구: `gh pr merge`, force push(검증 세션의 `--force-with-lease=<branch>:<sha>` 한 형태만 허용), 기본 브랜치 push, 깨우기와 Monitor. 구현 세션은 추가로 `gh issue/pr create`와 `git add -A`·`.`도 막힙니다.
- 머지할 때마다 큐가 그 조각의 worktree, 로컬 브랜치, 원격 브랜치를 지웁니다(`queue.cleanup_merged`, 기본 켬). 각각이 머지된 PR의 마지막 커밋에 그대로 있고 worktree에 저장 안 한 변경이 없을 때만 지우고, 아니면 남겨 두고 이유를 로그에 적습니다. 정리가 실패해도 큐는 멈추지 않습니다.
- 셸을 연 뒤에 플러그인을 업데이트했다면 `sdd-impl-queue`가 아직 옛 버전일 수 있습니다. 큐는 새 세션이 불러오는 버전을 확인하고, 다르면 그 버전의 큐가 대신 돌게 합니다. 업데이트는 큐가 도는 중이 아니라 끝난 뒤에 하세요. 도중에 하면 그 뒤에 뜬 세션은 옛 큐에서 새 스킬로 돕니다.
- 세션은 자동 메모리 없이 돕니다(`queue.auto_memory`, 기본 끔). 지난 MEMORY.md 상태 줄이 gh나 plan의 조각 표와 어긋나 판단을 흐리지 않게 하려는 것입니다.
- validate가 조각을 INVALID로 판정하면 큐가 그 근거를 새 구현 세션에 한 번 넘겨 고치게 하고, 또 다른 새 세션에서 다시 검증합니다. 같은 조각이 두 번째로 INVALID면 task를 멈춥니다. `queue.fix_invalid`를 false로 두면 첫 INVALID에서 멈추므로, 무엇이든 고치기 전에 사람이 먼저 볼 수 있습니다. 근거는 남겨 둡니다. 그 조각을 다시 검증할 때는 이번 큐든 나중 큐든 새 세션이 그 근거를 받습니다. 그 조각을 고치지 않고 task를 다시 돌리면 바로 멈춥니다.
- 그 밖에 머지로 끝나지 않으면 그 task를 멈추고 다음 task로 넘어갑니다. 멈춘 task에 의존하는 task는 스스로 멈춥니다. 사용량 한도나 환경 문제가 생기거나 task가 연속 두 번 멈추면 큐가 끝납니다. 민감 경로가 바뀌어 사람에게 머지를 맡긴 PR은 이 횟수에 넣지 않습니다. `summary.log`에 이유가 남고, 마지막에 멈춘 task와 실행하지 않은 task가 나옵니다. 세션이 멈추지는 않았지만 이상하다고 보고한 문제의 건수도 함께 나옵니다(내용은 같은 폴더의 `reports.tsv`). 원인을 고친 뒤 그 task들을 다시 실행합니다. 중간부터 이어서 할 수 있는 task라면 멈춘 이유 아래 `resume:` 줄에 붙여 넣을 명령이 나옵니다(변수 설명은 `sdd-impl-queue` 머리 주석에 있습니다).

### 머지 관문

PR 번호는 모델 출력에서 나오므로, 큐는 기다리거나 머지하기 전에 GitHub와 대조합니다.

```mermaid
flowchart TD
  S["AUTO_RESULT: ok pr=N head=SHA"] --> O{"이번 run의 PR인가?<br/>head 브랜치 = 초안의 브랜치<br/>base = 기본 브랜치<br/>작성자 = gh 로그인"}
  O -- 아니오 --> STOP(["task 정지"])
  O -- 예 --> M{"queue.merge"}
  M -- manual --> W["사람이 머지할 때까지 대기"]
  M -- auto --> F{"파일 목록을 끝까지 읽었나?<br/>민감 경로 변경 없음?<br/>head = 검증한 커밋?"}
  F -- 아니오 --> STOP
  F -- 예 --> C{"고정한 head의 검사<br/>필수 이름이 모두 SUCCESS"}
  C -- 아니오 --> STOP
  C -- 예 --> G["gh pr merge --match-head-commit"]
  C -- "CI 결과가 없고<br/>queue.local_check가 있음" --> L{"고정한 head에서<br/>따로 만든 worktree로 실행"}
  L -- 실패 --> STOP
  L -- 통과 --> G
```

`queue.local_check`에는 CI와 같은 일을 하는 명령 하나를 적습니다. 큐는 CI 결과가 없을 때만 이 명령을 돌립니다. 필수 검사가 없는 저장소에서 실패한 검사도 없을 때, 또는 GitHub 결제 문제로 필수 검사가 시작되지 못했을 때입니다. 실제로 돌아서 실패한 검사가 있으면 항상 task를 멈춥니다. 명령은 PR의 커밋에 기본 브랜치를 합친 상태에서 돌기 때문에, 따로는 통과해도 함께 있으면 깨지는 PR을 잡아냅니다. 합치다 충돌하면 task를 멈춥니다. 이 명령은 validate와 마찬가지로 PR의 코드를 내 컴퓨터에서 실행합니다.

> [!IMPORTANT]
> 금지 목록은 보안 경계가 아니라 안전장치입니다. 명령 접두어로 막는 규칙이라 다른 모양의 명령으로 돌아갈 수 있습니다. 기본 브랜치에 서버 쪽 보호(직접 push 금지, 필수 검사, 가능하면 리뷰)를 걸고, 세션이 쓰는 토큰은 기본 브랜치에 push하거나 머지할 수 없는 권한으로 두세요.

## 필요한 것

- Claude Code 2.1.332 이상
- `git`, `gh`(로그인), `jq`, `bash`, `perl`
- `review.secrets_scan`을 쓰면 `gitleaks`(기본으로 켜져 있음)
- GitHub 저장소. `queue.merge=auto`를 쓰려면 필수 CI 검사나 `queue.local_check` 명령도 있어야 합니다

## 설치

```bash
claude plugin marketplace add thswlsqls/sdd-impl
claude plugin install sdd-impl@sdd-impl
```

팀 저장소에서 쓰려면 저장소의 `.claude/settings.json`에 아래를 넣습니다. 이것만으로는 설치되지 않으므로 사람마다 `claude plugin install sdd-impl@sdd-impl --scope project`를 한 번 실행합니다.

```json
{
  "extraKnownMarketplaces": {
    "sdd-impl": { "source": { "source": "github", "repo": "thswlsqls/sdd-impl" } }
  },
  "enabledPlugins": { "sdd-impl@sdd-impl": true }
}
```

플러그인 옵션 `worktree_root`(선택)로 내 기계에서 worktree를 만들 위치를 정합니다. `/plugin configure sdd-impl@sdd-impl`나 `claude plugin install sdd-impl@sdd-impl --config worktree_root=<dir>`로 설정합니다.

## 프로젝트 파일

```
<repo>/.sdd-impl/
├── config.json          # 저장소 사실: 빌드·시험 명령, 계약 체크리스트, 고감도 경로, 리뷰 예산, verify와 queue
├── inputs/tasks/        # task-NN-*.md
├── inputs/prompts/      # prompt-NN-*.md
├── .gitignore           # output/
└── output/              # (git 밖) <work-key>/plan.md, <run>/{issues,prs}/, _queue/ 로그, _metrics.tsv
```

| config 블록 | 담는 것 |
|---|---|
| `project`, `paths` | 저장소 이름, 기본 브랜치, 코드 루트, inputs·output·worktree 위치 |
| `build` | 단위 시험, 캐시를 끈 증명 시험, 전체 빌드와 그 조건, 모듈의 의존 모듈 |
| `contract_checklist` | 변경 하나가 양쪽을 같은 커밋에서 바꿔야 하는 자리와 각각의 check 명령 |
| `conventions`, `sensitive_areas` | 커밋 제목 형식, 언어, 시험·린트 규칙, 스펙 없이 건드리지 않는 경로 |
| `review_budget`, `doc_limits` | 조각 크기 상한, 이슈·PR·계획 분량 상한 |
| `verify`, `review` | 격리 스택 명령과 e2e, 경로별 코드 리뷰 수준, 비밀값 검사 |
| `queue` | 머지 방식, 필수 검사, 로컬 검사, 권한 모드, 선택적 모델·effort 고정, 상한 |

설명이 달린 전체 예시는 [config.example.json](plugins/sdd-impl/config/config.example.json)에 있습니다. `$`로 시작하는 키는 설명입니다.

## 저장소 구성

```
.claude-plugin/marketplace.json     # 이 저장소는 플러그인 하나짜리 marketplace
plugins/sdd-impl/
├── .claude-plugin/plugin.json
├── skills/{init,spec,impl,validate,verify,queue}/SKILL.md
├── skills/impl/templates/          # plan.md, issue.md, pr.md
├── skills/spec/templates/          # task.md, prompt.md
├── bin/sdd-impl-queue              # 플러그인이 켜져 있으면 Bash 도구 PATH에 들어감
├── bin/sdd-impl-size
├── bin/sdd-impl-report             # 세션이 멈출 정도가 아닌 문제를 보고할 때 씀
├── bin/sdd-impl-stack              # 확인용 로컬 스택을 한 번에 하나만: 대기, 잠금, 내리기
└── config/{config.example.json,unattended-rules.md}
```

## 현재 상태와 한계

- v0.1입니다. 시험한 것: 플러그인과 marketplace 검증, GitHub에서 설치, headless에서 스킬 로드, 임시 저장소에서 impl(push, 초안)과 validate(게이트)까지 큐 실행. 머지 관문은 `gh` 응답을 흉내 낸 단위 시험으로 확인했습니다.
- 실제 GitHub 저장소([thswlsqls/sdd-impl-e2e](https://github.com/thswlsqls/sdd-impl-e2e), 2026-11-30)에서 설치한 플러그인으로 끝까지 돌렸습니다. 둘째가 첫째에 기대는 task 2개를 큐에 넣었고, 검증 세션이 각각 이슈와 PR을 열었으며, 큐가 필수 검사 통과를 확인한 커밋에 고정해 둘 다 머지했습니다. 세션 4개에 약 6분, Claude 사용량 약 $2.3이 들었습니다.
- `sdd-impl-queue`는 macOS에서 시험한 bash 스크립트입니다. 이식 가능한 도구만 쓰지만(`sed -i` 대신 `perl -pi`) Linux에서는 돌려 보지 않았습니다.
- task 하나에서 조각은 한 번에 하나씩입니다. 앞 조각이 머지된 뒤에야 다음 조각을 시작합니다.

## 개발

```bash
claude --plugin-dir ./plugins/sdd-impl              # 설치 없이 로드
claude plugin validate . --strict                     # marketplace
claude plugin validate ./plugins/sdd-impl --strict    # 플러그인
SDD_IMPL_PLUGIN_DIR=$PWD/plugins/sdd-impl plugins/sdd-impl/bin/sdd-impl-queue 01   # 큐를 개발판으로
```

릴리스마다 `plugin.json`의 `version`을 올립니다. 설치된 사본은 이 값이 바뀔 때만 업데이트됩니다.

## 라이선스

[MIT](LICENSE)
