<p align="right">
  <a href="./README.md">English</a> | <a href="./README.ko.md">한국어</a> | <strong>简体中文</strong>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="sdd-impl" width="240">
  </picture>
</p>

<p align="center">
  充分发挥 Claude Code 能力的轻薄一层
</p>

这是一个把书面规格变成已合并 PR 的 Claude Code 插件。你写好一对 task/prompt 规格后，一个会话会读代码、制定计划，把工作切成审阅者一次能读完的 PR 切片，并在 git worktree 中实现其中一个切片。第二个会话从全新的上下文开始，对照计划、diff 和关闭缓存的重新构建再次检查，通过后才创建 issue 和 PR。队列会无人值守地依次运行多个任务。

## 设计初衷与实测结果

把较长的工作交给编码代理时，每个会话结束后都要有人检查结果，再启动下一步。sdd-impl 的初衷是：你写好规格之后，即使人不在，实现、验证和 PR 也能继续推进。

> [!NOTE]
> **第一原则：最大限度地发挥模型提供商的编码代理 harness 的能力，并随它的每次进步直接受益。**
> sdd-impl 不替代理做任何工作。设计、编码和测试都留在 Claude Code 自己的主循环里，阅读只在有必要时才分派出去。不设按角色划分的子代理，也不固定模型和 effort。插件只决定给代理什么、什么时候给，因此模型和 harness 的每次发布都能直接生效。

| 要解决的问题 | sdd-impl 的做法 | 实测确认的结果 |
|---|---|---|
| 每个会话结束后都要有人启动下一步 | **无人值守队列**：读取会话留下的一行结果（`AUTO_RESULT`），进入下一个切片或下一个任务。停止时会记录原因 | 在前身的记录中，会话结束的 1,563 处里有 1,269 处（81%）自动进入了下一步。sdd-impl 的队列在前面两个任务停止之后，仍然运行并合并了一个独立任务 |
| 改动太大时难以一次处理 | **切分工作**：读完代码后按审阅预算（`review_budget`）划定 PR 边界。每个切片对应一个分支、一个 worktree 和一个 PR | 切分 2 个小型测试任务时，切片的实际大小是预估的 1.06 倍（中位数），最大为 1.45 倍 |
| 实现会话说已完成，缺陷却仍然存在 | **新会话复核**：由不与实现会话共享上下文的会话再次检查。只有它可以创建 issue 和 PR | 在前身的记录中，565 次已完成的实现里有 71 次（13%）在创建 PR 之前被查出缺陷。sdd-impl 的验证会话把确认后放行的 5 个行为问题（3 个 PR）全部写进了 PR 正文 |
| 规格含糊时，代理会凭猜测实现 | **task/prompt 对**：把目标、验收标准、需要先读的内容、附带推荐答案的问题和已经做出的决定交给会话 | 遇到含糊的测试任务时停了下来；同一任务写明推荐答案后，一直执行到合并 |
| 无人值守运行可能合并有风险的改动 | **合并关口**：确认必需检查、敏感路径和已验证的提交之后才合并 | 包括合并关口在内的 58 项队列测试全部通过。实际运行的队列拒绝了自动合并修改 `.github/` 的 PR |

“前身的记录”是指 sdd-impl 所源自的非公开流水线自 2026 年 11 月起的运行记录，其中哪些算缺陷由 AI 模型判定。其余结果来自 2026 年 12 月运行 sdd-impl v0.1.7 以及纳入 v0.1.10 的代码。

## 工作方式

```mermaid
flowchart TD
  I["/sdd-impl:init<br/>.sdd-impl/config.json"] --> S["/sdd-impl:spec<br/>task + prompt"]
  S --> P["/sdd-impl:impl<br/>计划 + 切片"]
  P --> A{{"批准计划<br/>(一次)"}}
  A --> W["实现一个切片<br/>在 worktree 中<br/>测试、push、草稿"]
  W --> V["/sdd-impl:validate<br/>新会话<br/>5 道关卡"]
  V -->|VALID| PR["Issue + PR"]
  V -->|INVALID 或不确定| R["报告依据<br/>不提交"]
  PR --> M["合并<br/>manual 或 auto"]
  M -->|还有切片| W
```

| 步骤 | 命令 | 作用 |
|---|---|---|
| 0 | `/sdd-impl:init` | 读取仓库的构建文件、CI 和贡献文档，起草 `.sdd-impl/config.json`（经你批准后保存） |
| 1 | `/sdd-impl:spec <设计文档 \| issue=#N \| 文字说明>` | 编写 task/prompt 对：验收标准、约束、附带推荐答案的问题 |
| 2 | `/sdd-impl:impl task=01` | 一次性展示计划和切片供你批准，在 worktree 中实现一个切片并 push，留下 issue/PR 草稿 |
| 3 | 在新会话中运行 `/sdd-impl:validate <run 文件夹>` | 通过 5 道关卡后创建 issue 和 PR |
| 4 | `/sdd-impl:queue 01 02+03`，或在终端运行 `sdd-impl-queue 01 02+03` | 对每个任务无人值守地重复 2 → 3 → 合并 |

`verify.enabled` 打开时，impl 和 validate 会调用 `/sdd-impl:verify`。它启动一个隔离的本地环境，用浏览器或请求走一遍改动涉及的流程，运行 e2e 命令，无论结果如何最后都会关闭环境。如果其他环境占用了锁或端口，它会等待（`verify.wait_min`，默认 30 分钟），之后仍被占用则跳过检查，并在 PR 和队列的 `summary.log` 中注明。把 `verify.required` 设为 true 时，即使 `merge=auto` 也会把这样的 PR 留给人处理。

<details>
<summary>切片的生命周期</summary>

唯一的状态是计划里的切片表。下一次运行会读取它并用 `gh` 刷新 PR 状态，因此前一个切片进入默认分支之前，不会开始下一个切片。

```mermaid
stateDiagram-v2
  direction LR
  [*] --> planned
  planned --> pushed: impl push 分支并写草稿
  pushed --> submitted: validate 通过关卡并创建 PR
  submitted --> merged: 由人或队列合并
  submitted --> closed: 未合并即关闭
  merged --> [*]
```

切片按审阅者能单独判断的一组验收标准来切。每个切片的预估生产代码行数控制在 `plan_prod_lines`（默认 320）以内；实测通常约为预估的 1.25 倍，这个余量已预先扣除。实测超过 `hard_prod_lines`（500）时，会话会停止。

</details>

<details>
<summary>验证关卡</summary>

单独设立验证会话，是为了不继承实现方的自信。它只用 diff 和构建来核对草稿中的说法，只有在有证据时才判定失败。

```mermaid
flowchart TD
  A["A. 确定目标<br/>分支、提交、push"] --> B1["B1. 草稿 vs 计划 vs diff<br/>每条标准都有实现和测试"]
  B1 --> B2["B2. 分支整洁<br/>无 .sdd-impl/ 文件、是否落后"]
  B2 --> B3["B3. 构建实证<br/>关闭缓存，列出的测试确实运行"]
  B3 --> B4["B4. 提交格式<br/>标题、占位符、篇幅"]
  B4 --> B5["B5. /code-review + 密钥扫描"]
  B5 --> D{判定}
  D -->|VALID| C["C. 落后则 rebase<br/>创建 issue + PR"]
  D -->|INVALID| X["报告缺陷<br/>分支和草稿保持不变"]
  D -->|不确定| H["询问人工<br/>任务停止"]
```

代码审查确认的缺陷，在违反需求、损害数据或访问权限、或在正常使用中出现时会阻止 PR。其他已确认的缺陷写入 PR 正文的 "Known limits"。修复后重新验证时，修复之前就存在的缺陷只有在损害数据或访问权限、或使某条完成标准的基本情况失败时才会阻止。

端口被占用、缺少 Docker 或工具、超时，属于环境问题而不是缺陷：判定为不确定，绝不当作通过。

</details>

## 无人值守队列

```mermaid
sequenceDiagram
  participant Q as sdd-impl-queue
  participant I as 实现会话
  participant V as 验证会话
  participant G as GitHub
  Q->>I: claude -p "/sdd-impl:impl task=NN" + 无人值守规则
  I->>G: push 切片分支
  I-->>Q: AUTO_RESULT: ok run={dir} slices_left={n}
  Q->>V: claude -p "/sdd-impl:validate {dir}"
  V->>G: 创建 issue + PR
  V-->>Q: AUTO_RESULT: ok pr={number} head={sha}
  Q->>G: 是本次 run 的 PR 吗？(head 分支、base、作者)
  alt queue.merge = auto
    Q->>G: 等待检查，固定在已检查的 head 上合并
  else queue.merge = manual
    Q->>G: 轮询直到有人合并
  end
  Q->>Q: 下一个切片，然后下一个任务
```

- 每个会话都通过 `--append-system-prompt` 附加 [unattended-rules.md](plugins/sdd-impl/config/unattended-rules.md)。技能中需要询问人的地方，一律变成"采用推荐答案"或"停止"。
- 禁用的工具：`gh pr merge`、force push（只允许验证会话的 `--force-with-lease=<branch>:<sha>` 这一种形式）、push 到默认分支、唤醒和 Monitor。实现会话还禁止 `gh issue/pr create` 和 `git add -A`/`.`。
- 每次合并后，队列会删除该切片的 worktree、本地分支和远程分支（`queue.cleanup_merged`，默认开启）。只有当它们仍停在已合并 PR 的最后一个提交上、且 worktree 没有未提交的改动时才删除，否则保留并在日志中写明原因。清理失败不会让队列停止。
- 如果在打开 shell 之后更新了插件，`sdd-impl-queue` 可能仍是旧版本。队列会检查新会话加载的是哪个版本，如果不同，就改由那个版本的队列运行。请在队列结束后再更新，不要在运行途中更新，否则之后启动的会话会在旧队列中使用新技能。
- 会话不加载自动记忆（`queue.auto_memory`，默认关闭），以免 MEMORY.md 中过时的进度记录与 gh 和 plan 的切片表相矛盾。
- validate 判定切片 INVALID 时，队列会把依据交给一个新的实现会话修复一次，再由另一个新会话重新验证。同一切片第二次 INVALID 时，任务停止。把 `queue.fix_invalid` 设为 false 时，第一次 INVALID 就会停止，便于人在改动之前先查看。依据会保留下来：无论在本次队列还是之后的队列中再次验证该切片，新会话都会收到它。如果没有修改该切片就重新运行任务，任务会立即停止。
- 其他任何没有以合并结束的情况都会停止该任务，队列继续运行下一个任务。依赖已停止任务的任务会自行停止。遇到用量上限、环境问题或连续两个任务停止时，队列结束。因改动敏感路径而留给人合并的 PR 不计入这个次数。`summary.log` 记录每个原因，并在末尾列出已停止和未运行的任务，以及会话报告的、未导致停止的问题数量（内容见同一文件夹中的 `reports.tsv`）。修复原因后重新运行这些任务。如果任务可以从中途继续，停止原因下面的 `resume:` 行会给出可直接粘贴的命令（变量说明见 `sdd-impl-queue` 文件头注释）。

### 合并关口

PR 编号来自模型输出，所以队列在等待或合并之前会先与 GitHub 核对。

```mermaid
flowchart TD
  S["AUTO_RESULT: ok pr=N head=SHA"] --> O{"是本次 run 的 PR 吗？<br/>head 分支 = 草稿中的分支<br/>base = 默认分支<br/>作者 = gh 登录账号"}
  O -- 否 --> STOP(["停止任务"])
  O -- 是 --> M{"queue.merge"}
  M -- manual --> W["等待有人合并"]
  M -- auto --> F{"完整读取了文件列表？<br/>没有改动敏感路径？<br/>head = 验证过的提交？"}
  F -- 否 --> STOP
  F -- 是 --> C{"固定 head 上的检查<br/>每个必需名称都是 SUCCESS"}
  C -- 否 --> STOP
  C -- 是 --> G["gh pr merge --match-head-commit"]
  C -- "CI 没有结果，<br/>且设置了 queue.local_check" --> L{"在独立 worktree 中<br/>对固定 head 运行"}
  L -- 失败 --> STOP
  L -- 通过 --> G
```

`queue.local_check` 是一条与 CI 做同样工作的命令。队列只在 CI 没有结果时运行它：仓库没有必需检查且没有失败的检查，或者必需检查因 GitHub 计费问题从未启动。只要有检查真正运行并失败，任务就会停止。命令在 PR 提交合并了默认分支之后的状态上运行，因此能发现单独通过、合在一起却出错的 PR；若合并冲突，任务停止。与 validate 一样，这条命令会在你的机器上运行 PR 的代码。

> [!IMPORTANT]
> 禁用列表是防护措施，不是安全边界：按命令前缀拦截的规则可以被换一种写法的命令绕过。请在服务器端保护默认分支（禁止直接 push、必需检查，条件允许时要求审阅），并让会话使用的令牌无法向默认分支 push 或合并。

## 环境要求

- Claude Code 2.1.332 或更高版本
- `git`、`gh`（已登录）、`jq`、`bash`、`perl`
- 设置了 `review.secrets_scan` 时需要 `gitleaks`（默认开启）
- 一个 GitHub 仓库。使用 `queue.merge=auto` 时还需要必需的 CI 检查，或一条 `queue.local_check` 命令

## 安装

```bash
claude plugin marketplace add thswlsqls/sdd-impl
claude plugin install sdd-impl@sdd-impl
```

在团队仓库中使用时，把下面的内容加入仓库的 `.claude/settings.json`。这本身不会安装插件：每个人需要运行一次 `claude plugin install sdd-impl@sdd-impl --scope project`。

```json
{
  "extraKnownMarketplaces": {
    "sdd-impl": { "source": { "source": "github", "repo": "thswlsqls/sdd-impl" } }
  },
  "enabledPlugins": { "sdd-impl@sdd-impl": true }
}
```

插件选项 `worktree_root`（可选）用于设置本机上创建 worktree 的位置。可通过 `/plugin configure sdd-impl@sdd-impl` 或 `claude plugin install sdd-impl@sdd-impl --config worktree_root=<dir>` 设置。

## 项目文件

```
<repo>/.sdd-impl/
├── config.json          # 仓库事实：构建/测试命令、契约清单、敏感路径、审阅预算、verify 和 queue
├── inputs/tasks/        # task-NN-*.md
├── inputs/prompts/      # prompt-NN-*.md
├── .gitignore           # output/
└── output/              # （不进 git）<work-key>/plan.md、<run>/{issues,prs}/、_queue/ 日志、_metrics.tsv
```

| 配置块 | 内容 |
|---|---|
| `project`、`paths` | 仓库名、默认分支、代码根目录，以及 inputs、output、worktree 的位置 |
| `build` | 单元测试、关闭缓存的证明测试、完整构建及其触发条件、模块的依赖模块 |
| `contract_checklist` | 一处改动必须在同一提交中同时修改两侧的位置，各自带有检查命令 |
| `conventions`、`sensitive_areas` | 提交标题格式、语言、测试和 lint 规则；没有规格时不碰的路径 |
| `review_budget`、`doc_limits` | 切片大小上限；issue、PR 和计划的篇幅上限 |
| `verify`、`review` | 隔离环境命令和 e2e；按路径决定的代码审阅级别、密钥扫描 |
| `queue` | 合并方式、必需检查、本地检查、权限模式、可选的模型/effort 固定、各项上限 |

带注释的完整示例见 [config.example.json](plugins/sdd-impl/config/config.example.json)。以 `$` 开头的键是注释。

## 仓库结构

```
.claude-plugin/marketplace.json     # 本仓库是只含一个插件的 marketplace
plugins/sdd-impl/
├── .claude-plugin/plugin.json
├── skills/{init,spec,impl,validate,verify,queue}/SKILL.md
├── skills/impl/templates/          # plan.md、issue.md、pr.md
├── skills/spec/templates/          # task.md、prompt.md
├── bin/sdd-impl-queue              # 插件启用时位于 Bash 工具的 PATH 中
├── bin/sdd-impl-size
├── bin/sdd-impl-report             # 会话用它报告未导致停止的问题
├── bin/sdd-impl-stack              # 同一时间只运行一个本地验证环境：等待、加锁、关闭
└── config/{config.example.json,unattended-rules.md}
```

## 现状与限制

- v0.1。已测试：插件和 marketplace 校验、从 GitHub 安装、headless 下加载技能，以及在临时仓库中运行队列，经过 impl（push、草稿）和 validate（关卡）。合并关口用模拟的 `gh` 响应做了单元测试。
- 已用安装好的插件在真实 GitHub 仓库（[thswlsqls/sdd-impl-e2e](https://github.com/thswlsqls/sdd-impl-e2e)，2026-11-30）上端到端跑通：队列中有 2 个任务，第二个依赖第一个。验证会话分别创建了 issue 和 PR，队列在必需检查通过后固定在已检查的提交上把两者都合并了。4 个会话约用时 6 分钟，Claude 用量约 $2.3。
- `sdd-impl-queue` 是在 macOS 上测试的 bash 脚本。它只使用可移植的工具（用 `perl -pi` 代替 `sed -i`），但尚未在 Linux 上试过。
- 每个任务一次只处理一个切片：前一个切片合并后才开始下一个。

## 开发

```bash
claude --plugin-dir ./plugins/sdd-impl              # 不安装直接加载
claude plugin validate . --strict                     # marketplace
claude plugin validate ./plugins/sdd-impl --strict    # 插件
SDD_IMPL_PLUGIN_DIR=$PWD/plugins/sdd-impl plugins/sdd-impl/bin/sdd-impl-queue 01   # 用开发版运行队列
```

每次发布都要提高 `plugin.json` 中的 `version`；已安装的副本只有在它变化时才会更新。

## 许可证

[MIT](LICENSE)
