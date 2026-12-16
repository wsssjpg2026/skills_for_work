# 个人 agent 技能库

这个仓库就是 `~/.agents` 目录，保存我在各个编程 agent 之间共用的技能，目前 61 个。技能由 [`npx skills`](https://skills.sh/) 安装和更新，仓库记录每次变化，换机器时直接克隆。

## 目录结构

| 路径 | 内容 |
|---|---|
| `skills/<名称>/SKILL.md` | 技能本体，部分技能附带参考文档、脚本或 `agents/openai.yaml`（Codex 的设置） |
| `.skill-lock.json` | `npx skills` 的全局 lock，记录每个技能的来源仓库、路径和内容哈希 |
| `.gitignore` | 默认忽略根目录下的一切，只放行 `README.md`、`.gitignore`、`.skill-lock.json` 和 `skills/` |

本机的 `skills/alma-*` 由 Alma 管理，`skills/orca-*` 和 `skills/orchestration` 由 Orca 管理，都不进仓库，也不在 lock 里。

## 在新机器上安装

前提是装好 git 和 Node.js，并且 `~/.agents` 还不存在。

```bash
git clone https://github.com/wsssjpg2026/skills_for_work.git ~/.agents
```

Codex 和 Gemini CLI 直接读取 `~/.agents/skills`，克隆完就能用。Claude Code 只读自己的配置目录，还要建一次链接：

```bash
export XDG_STATE_HOME=$(mktemp -d)
names=$(ls ~/.agents/skills | grep -vxE 'alma-.*|orca-.*|orchestration|code-review-from-claude|deep-research-from-claude|frontend-design')
npx skills add ~/.agents/skills -g -a claude-code codex -s $names -y
unset XDG_STATE_HOME
```

上面的命令在 bash 里运行。几个参数不能省：

- `XDG_STATE_HOME` 指向临时目录。从本地目录安装时，CLI 会把 lock 里的 GitHub 来源改写成本地路径，以后就无法更新。换个目录后，它改的是临时 lock。
- `-a claude-code codex` 要同时写两个。只写 `claude-code` 时 CLI 会复制文件，副本不会跟着 `~/.agents` 更新。
- `-s` 要列出名称。不要用 `-s '*'` 或 `--all`，否则会把 `alma-*`、`orca-*`、`orchestration` 和下一节排除的技能也装上。

链接建在 `~/.claude/skills`。如果设置了 `CLAUDE_CONFIG_DIR`，就建在 `$CLAUDE_CONFIG_DIR/skills`。每个配置目录都要单独装一次。

装完检查：

```bash
npx skills ls -g -a claude-code
git -C ~/.agents status --short   # 应该没有输出
```

## Claude Code 的特殊处理

61 个技能里有 58 个链接到 Claude Code，另外 3 个不装：

| 技能 | 原因 |
|---|---|
| `code-review-from-claude` | 按 Claude Code 的 `code-review` 插件改写，给其他 agent 用。Claude Code 里直接装插件 |
| `deep-research-from-claude` | 给其他 agent 用的深度研究技能。Claude Code 里用账号自带的 `anthropic-skills:deep-research` |
| `frontend-design` | 用 `/plugin` 安装的同名插件，内容相同，链接会让它出现两次 |

mattpocock 的 `code-review` 与 Claude Code 的内置命令同名。这里选择让它取代内置命令，因为 `implement` 和 `implement-spec` 按 `code-review` 这个名字调用它。装好后三种审查这样调用：

| 输入 | 实际运行 |
|---|---|
| `/code-review` | mattpocock 的两轴审查，检查仓库规范（Standards）和需求（Spec），要给对比起点，例如 `/code-review main` |
| `/review` | Claude Code 内置审查，找 bug，可以指定强度，也可以加 `--fix` |
| `/code-review:code-review` | Anthropic 官方插件的 PR 审查，需要先装插件 |

以上结果在 Claude Code 2.1.332 上测过。有两点限制：

- 内置审查只能手动输入 `/review`，Claude 自己无法通过 Skill 工具调用它。
- mattpocock 的文档承认审查子 agent 可能再次调用 `/code-review`，层层派生。无人值守时留意 agent 数量。

想恢复内置的 `/code-review`，删掉 Claude Code 技能目录里的 `code-review` 链接。更新这个技能或重新运行安装命令会再次建立链接，所以还要把 `code-review` 加进安装命令的 `grep -vxE` 排除列表和更新一节的清理命令。

## 日常维护

以下命令从 GitHub 取技能，会正常更新 lock，不要设置 `XDG_STATE_HOME`。改动只落在本地，检查后再提交：

```bash
git -C ~/.agents status --short
git -C ~/.agents diff
```

### 更新

```bash
npx skills update <名称> -g -y   # 更新指定技能
npx skills update -g -y          # 更新全部
```

技能文件是各 agent 共用的，更新会同时影响 Codex、Gemini CLI 和 Claude Code。

CLI 会把更新到的技能重新链接到它检测到的 agent，其中包括 Claude Code。排除的 3 个技能如果有更新，也会被链接上。更新后运行一次清理：

```bash
for n in code-review-from-claude deep-research-from-claude frontend-design; do
  rm -f "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills/$n"
done
```

这里的 `rm -f` 只删除链接，不会动 `~/.agents` 里的文件。

### 新增

```bash
npx skills add <owner>/<repo> -g -a claude-code codex -s <名称> -y
```

新增后把技能补进下面的清单。

### 删除

```bash
npx skills remove <名称> -g -y
```

这会删除技能目录、lock 条目和当前 Claude Code 配置目录里的链接。如果有多个配置目录，其他目录里会留下失效链接，要用下面“在另一台机器同步”里的命令清理。新增和更新也只给当前配置目录建链接。

只想在 Claude Code 里停用某个技能，删掉 Claude Code 技能目录里的链接，并像 `code-review` 那样加进两处排除列表。

### 修改

第三方技能不要直接改。上游有新版本时，`npx skills update` 会覆盖本地修改。自己维护的 `*-from-claude` 两个技能在 [wsssjpg2026/skills](https://github.com/wsssjpg2026/skills) 里改，再用 `npx skills update` 同步过来。

### 在另一台机器同步

```bash
git -C ~/.agents pull --ff-only
```

已有的链接不用重建。如果拉取后多了新技能，重新运行安装一节的 Claude Code 命令。

如果拉取的提交删除了技能，Claude Code 目录里会留下失效链接。下面的命令会删除该目录里所有失效链接（需要 GNU find）：

```bash
find "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills" -maxdepth 1 -xtype l -delete
```

## 技能清单

“手动”表示技能设了 `disable-model-invocation: true`，在 Claude Code 里只能由你输入 `/名称` 调用。其余技能 agent 可以自己判断何时使用。Codex 看的是 `agents/openai.yaml` 里的 `allow_implicit_invocation: false`。`deep-research-from-claude` 没有这个文件，Codex 可能会自动使用它。

### mattpocock/skills（26 个）

来源：<https://github.com/mattpocock/skills>。第一次在某个项目里使用这套技能前，先运行 `/setup-matt-pocock-skills`。不确定用哪个时，运行 `/ask-matt`。它可能推荐 `/diagnosing-bugs`，这个技能没有装。

| 技能 | 手动 | 用途 |
|---|---|---|
| `ask-matt` | 是 | 根据当前情况推荐合适的技能或流程 |
| `setup-matt-pocock-skills` | 是 | 为仓库配置 issue 跟踪、triage 标签和领域文档布局 |
| `grilling` | | 连续追问，检验计划、决定或想法 |
| `grill-me` | 是 | 通过追问完善计划或设计 |
| `grill-with-docs` | 是 | 追问的同时写出 ADR 和术语表 |
| `to-questionnaire` | 是 | 把自己答不全的决定做成问卷，交给别人填 |
| `wayfinder` | 是 | 把一次会话做不完的工作拆成决策票地图，逐个解决 |
| `to-spec` | 是 | 把当前对话整理成 spec，发布到 issue 跟踪系统 |
| `to-tickets` | 是 | 把计划或 spec 拆成带阻塞关系的 ticket |
| `triage` | 是 | 按状态流程分类和核实 issue 与外部 PR，写出 agent 可执行的说明 |
| `implement` | 是 | 按 spec 或 ticket 实现，完成后调用 `code-review` |
| `implement-spec` | 是 | 用多个子 agent 实现 `/to-spec` 和 `/to-tickets` 的产出 |
| `tdd` | | 测试驱动开发 |
| `code-review` | | 按仓库规范和需求两条线审查改动 |
| `pr` | | 写 PR 正文 |
| `retro` | 是 | 复盘一次编码会话 |
| `prototype` | | 做一次性原型，回答设计问题 |
| `research` | | 查一手资料，把结论写成仓库里的 Markdown |
| `codebase-design` | | 设计深模块的共用词汇 |
| `domain-modeling` | | 建立和完善项目的领域模型 |
| `improve-codebase-architecture` | 是 | 扫描可以加深的模块，用 HTML 报告展示，再追问选中的一项 |
| `wizard` | | 生成交互式 bash 向导，带人完成只能由人做的步骤 |
| `handoff` | 是 | 把当前对话压缩成交接文档 |
| `teach` | 是 | 在当前工作区教用户一项技能或概念 |
| `wait-what` | 是 | 让 agent 把没说清楚的上一条消息重讲一遍 |
| `writing-for-agents` | | 编写给 agent 看的文档，如技能、AGENTS.md、CLAUDE.md |

### michael-denyer/pstack-claude（29 个）

来源：<https://github.com/michael-denyer/pstack-claude>。

| 技能 | 用途 |
|---|---|
| `benchmark-checklist` | 汇报性能数据前检查测量是否可信 |
| `bro` | 用白话重述上一条消息，不用黑话 |
| `show-me-your-work` | 为长时间或无人值守的工作记录 TSV 决策日志 |
| `typescript-best-practices` | TypeScript 规范，处理 `.ts`、`.tsx` 时生效 |
| `unslop` | 去掉文字里的 AI 腔 |

其余 24 个 `principle-*` 是工作原则，设了 `user-invocable: false`。在 Claude Code 里它们不出现在 `/` 菜单，由 agent 按情境使用。

| 技能 | 适用情境 |
|---|---|
| `principle-attack-the-premise` | 同一前提下的多次修复都失败，先检验前提 |
| `principle-boundary-discipline` | 写校验、错误处理或框架适配，把防护集中在系统边界 |
| `principle-build-the-lever` | 做非琐碎的工作，造工具来完成或证明它 |
| `principle-encode-lessons-in-structure` | 同一条指令写了第二遍，改成 lint、检查或脚本 |
| `principle-exhaust-the-design-space` | 遇到没有先例的交互或架构决定，先做 2 到 3 个原型比较 |
| `principle-experience-first` | 权衡产品、体验和功能范围，用户体验优先于实现方便 |
| `principle-explain-the-number` | 测量前和采信测量结果前，弄清是什么限制了这个数字 |
| `principle-fix-root-causes` | 调试时追到最先出错的位置再修 |
| `principle-foundational-thinking` | 写逻辑前先定好核心类型和数据结构 |
| `principle-guard-the-context-window` | 上下文快满时，把大块内容交给子 agent |
| `principle-laziness-protocol` | 重构或想加抽象时，偏向删除和最小改动 |
| `principle-make-operations-idempotent` | 设计会崩溃重试的操作，保证最终状态一致 |
| `principle-migrate-callers-then-delete-legacy-apis` | 引入新的内部 API 时，同一批迁移调用方并删除旧 API |
| `principle-minimize-reader-load` | 代码难以追踪时，减少层数和隐藏状态 |
| `principle-model-the-domain` | 写有状态的逻辑，或代码分支多、多处重复同一结构假设 |
| `principle-never-block-on-the-human` | 工作可逆，却想问“要不要做” |
| `principle-outcome-oriented-execution` | 按阶段重写或迁移时，直接收敛到目标架构 |
| `principle-prove-it-works` | 宣布完成前，用真实产物验证 |
| `principle-redesign-from-first-principles` | 把新需求并入已有设计 |
| `principle-separate-before-serializing-shared-state` | 多个并发方可能写同一状态，先消除共享 |
| `principle-sequence-verifiable-units` | 多步工作拆成可验证的小单元，逐个检查 |
| `principle-subtract-before-you-add` | 新增或重构前，先删掉无用代码 |
| `principle-test-behavior-not-implementation` | 写测试时，断言用户能观察到的行为 |
| `principle-type-system-discipline` | 在静态类型语言里设计类型，让非法状态无法表示 |

### 其他来源（6 个）

| 技能 | 来源 | 手动 | 用途 |
|---|---|---|---|
| `code-review-from-claude` | [wsssjpg2026/skills](https://github.com/wsssjpg2026/skills) | | 审查 PR 的 bug，以及是否符合 CLAUDE.md、AGENTS.md |
| `deep-research-from-claude` | [wsssjpg2026/skills](https://github.com/wsssjpg2026/skills) | 是 | 用子 agent 做多来源研究，写成综合报告 |
| `show-me` | [humanlayer/skills](https://github.com/humanlayer/skills) | 是 | 用图、代码草图或 HTML 解释当前话题 |
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | | 前端视觉设计指导 |
| `less-is-more` | [sno-ai/sno-station-skills](https://github.com/sno-ai/sno-station-skills) | | 写最少的代码，删掉过度构建的部分 |
| `owner-intent-audit` | [sno-ai/sno-station-skills](https://github.com/sno-ai/sno-station-skills) | | 对照负责人的真实意图，检查 agent 写的计划、测试或代码 |

## 许可

各技能的版权归原作者所有，许可以来源仓库为准。`code-review-from-claude` 和 `frontend-design` 的目录里带有许可文件。
