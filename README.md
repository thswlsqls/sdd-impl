# sdd-impl

Spec-driven implementation pipeline for Claude Code. Write task/prompt specs, let one session plan and implement a reviewable PR slice in a git worktree, let a fresh session re-check and submit it, and queue tasks so they run back to back unattended.

Claude Code용 스펙 기반 구현 파이프라인입니다. 작업 지시(task·prompt 쌍)를 쓰면, 구현 세션이 리뷰할 수 있는 크기의 PR 조각으로 나눠 worktree에서 구현합니다. 그 결과는 새 세션이 다시 확인한 뒤 제출하고, 큐가 여러 작업을 이어서 무인으로 돌립니다.

## 설계 원칙

하니스를 얇게 둡니다. 탐색, 설계, 구현, 테스트는 Claude Code 메인 루프가 직접 합니다. 이 플러그인이 더하는 것은 세 가지뿐이라 모델과 하니스가 좋아지면 그대로 덕을 봅니다.

1. **의도 전달**: `inputs/`의 task·prompt 쌍이 세션에 맥락을 줍니다. 먼저 읽을 곳, 질문과 추천안, 확정 사항이 들어갑니다.
2. **작업 분할**: 코드를 읽은 뒤 리뷰 예산(`review_budget`)으로 PR 경계를 긋습니다. 조각 하나가 브랜치 하나, worktree 하나, PR 하나입니다.
3. **세션 분리와 큐**: 구현 세션과 검증·제출 세션은 컨텍스트를 나눕니다. 검증 세션은 diff와 캐시를 끈 빌드로만 판단하고, 이슈·PR 생성 권한은 여기에만 있습니다. 큐는 세션 마지막 줄의 `AUTO_RESULT`로 다음 단계를 정합니다.

모델과 effort를 고정하지 않습니다. 비워 두면 평소 Claude Code 설정을 따르므로, 하니스나 모델이 바뀌어도 config를 고칠 필요가 없습니다.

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

필요한 도구: `git`, `gh`(로그인), `jq`. `review.secrets_scan`을 쓰면 `gitleaks`도 필요합니다. Claude Code 2.1.332 이상이 필요합니다.

## 사용 순서

| 단계 | 명령 | 하는 일 |
|---|---|---|
| 0 | `/sdd-impl:init` | 저장소의 빌드 파일, CI, 기여 문서를 읽고 `.sdd-impl/config.json` 초안을 씁니다(승인 뒤 저장) |
| 1 | `/sdd-impl:spec <설계 문서 \| issue=#N \| 설명>` | task·prompt 쌍을 씁니다(수용 기준, 제약, 질문과 추천안) |
| 2 | `/sdd-impl:impl task=01` | 계획과 PR 조각을 한 번에 승인받고, 조각 하나를 worktree에서 구현해 push한 뒤 이슈·PR 초안을 남깁니다 |
| 3 | 새 세션에서 `/sdd-impl:validate <run 폴더>` | 게이트 5개(초안·계획·diff, 브랜치 정합, 캐시 끈 빌드, 제출 형식, 코드 리뷰와 비밀값 검사)를 거쳐 이슈·PR을 제출합니다 |
| 4 | `/sdd-impl:queue 01 02+03` 또는 터미널에서 `sdd-impl-queue 01 02+03` | 2→3→머지 대기를 task마다 무인으로 반복합니다 |

`/sdd-impl:verify`는 `verify.enabled`일 때 impl과 validate가 부릅니다. 격리된 로컬 스택을 띄우고 브라우저나 요청으로 흐름을 확인한 뒤 스택을 내립니다.

## 프로젝트 파일

```
<repo>/.sdd-impl/
├── config.json          # 저장소 사실: 빌드·시험 명령, 계약 체크리스트, 고감도 경로, 리뷰 예산, verify·queue 설정
├── inputs/tasks/        # task-NN-*.md
├── inputs/prompts/      # prompt-NN-*.md
├── .gitignore           # output/
└── output/              # (git 밖) <work-key>/plan.md, <run>/{issues,prs}/, _queue/ 로그, _metrics.tsv
```

예시 config는 [plugins/sdd-impl/config/config.example.json](plugins/sdd-impl/config/config.example.json)에 있습니다. `$`로 시작하는 키는 설명입니다.

## 무인 큐

- 세션마다 [unattended-rules.md](plugins/sdd-impl/config/unattended-rules.md)를 `--append-system-prompt`로 붙입니다. 사람에게 묻는 자리는 추천안 채택이나 정지로 바뀝니다.
- 금지 도구: `gh pr merge`, force push(검증 세션의 `--force-with-lease=<branch>:<sha>` 한 형태만 허용), 기본 브랜치 push, 깨우기·Monitor. 구현 세션은 추가로 `gh issue/pr create`와 `git add -A`·`.`가 막힙니다.
- 머지: `queue.merge=manual`(기본)은 사람이 머지할 때까지 기다립니다. `auto`는 필수 검사가 head 커밋에서 모두 통과했을 때만 그 커밋에 고정(`--match-head-commit`)해 머지합니다.
- 권한 모드: headless 세션은 질문에 답할 수 없습니다. 기본값 `bypassPermissions`와 위 금지 목록 조합으로 시험했습니다. 조직 정책에 맞게 `queue.permission_mode`를 정하세요.
- **금지 목록은 보안 경계가 아닙니다.** 명령 접두어로 막는 것이라 다른 모양의 명령으로 돌아갈 수 있습니다. 큐를 돌리는 저장소는 기본 브랜치에 서버 쪽 branch protection(직접 push 금지, 필수 검사, 가능하면 리뷰)을 걸고, 세션이 쓰는 토큰은 기본 브랜치에 push하거나 머지할 수 없는 권한으로 두세요.
- 큐는 머지하거나 기다리기 전에 PR이 이번 run의 것인지 확인합니다. head 브랜치가 run 초안의 브랜치와 같고, base가 기본 브랜치이며, 작성자가 큐를 돌리는 `gh` 로그인이어야 합니다. `auto`는 같은 이름의 검사가 모두 통과해야 머지하고, `.github/` 아래를 바꾼 PR(이름 바꾸기 포함)이나 파일 목록을 끝까지 읽지 못한 PR은 자동 머지하지 않습니다.
- 구독만 쓰려면 `queue.subscription_only=true`로 둡니다. API 키 환경 변수를 지우고 시작합니다.
- 멈추면 `summary.log` 마지막 줄에 이유가 있습니다. 고친 뒤 그 task 번호부터 다시 실행합니다. `SDD_IMPL_IMPL_NOTE`, `SDD_IMPL_RESUME_RUN`, `SDD_IMPL_RESUME_PR`로 이어서 할 수 있습니다(`sdd-impl-queue` 머리 주석 참고).

## 개발

```bash
claude --plugin-dir ./plugins/sdd-impl              # 설치 없이 로드
claude plugin validate . --strict                     # marketplace
claude plugin validate ./plugins/sdd-impl --strict    # 플러그인
SDD_IMPL_PLUGIN_DIR=$PWD/plugins/sdd-impl plugins/sdd-impl/bin/sdd-impl-queue 01   # 큐를 개발판으로
```

## License

MIT
