# Orca Worker 执行、探活与审查工作树规范

先读第 1 节判定执行方式；仅在 Orca 模式下继续读取第 2–4 节。下文 `ORCA` 为占位符（非 shell 变量），执行前替换为按 `orchestration` 技能解析出的可执行文件；通用编排命令与恢复流程以同版本 `ORCA skills get orchestration` 及各子命令 `--help` 为准。

## 1. 环境判定与执行方式锁定

按本次启动时的当前运行环境判定（续跑同样按当前环境与本次配置执行，不从 PR 继承他人的本地配置）：
1. **无 Orca 会话信号**：直接走 `defaults-and-cli.md` 的 **外部 CLI** 模式（Linux 纯终端绝不执行裸 `orca`）。
2. **确认处于 Orca 会话**：存在会话信号（`ORCA_CLI_COMMAND`、`ORCA_AGENT_SESSION_ID` 或 `ORCA_TERMINAL_HANDLE` 非空），且 `ORCA status --environment local --json` 退出码为 0、`result.runtime.reachable` 为 `true`、当前调用者可解析（聊天会话核对 `result.caller.orcaSessionId` 与 `live: true`，受管终端核对当前 handle 可解析）→ 采用 **Orca Worker** 模式。
3. **Orca 连接异常**：存在 Orca 信号但连接／调用者异常 → 停下按 `orchestration` 恢复指南处理或报告用户，不静默降级为 CLI，也不混跑。

- 单次运行统一使用一种执行方式；某个必需角色的 Worker 不可用时直接停下报告。
- **权限说明**：`worker-start` 无跳过权限确认参数，遵循用户在 Orca 中的新标签页设置（启动确认时注明「权限：随 Orca 设置」）。

## 2. 启动前轻探活（第 0 步）

不在开工前额外启动空 Worker，执行两层检查：
1. **Orca 侧目录核对**：确认 `status --environment local --json` 就绪后，运行 `ORCA agent models --environment local --agent <agent> --json`（指定工作区时加 `--worktree <选择器>`），核对本轮每个角色的模型 ID 在 `result.models[].id` 中且档位在该模型的 `efforts[].value` 中（严禁自行拼接 CLI 模型名）。
2. **底层 CLI 最小探活**：对本轮实际用到的去重底层 CLI 组合按 `defaults-and-cli.md` 第 3 节执行 `只回复 OK` 探活。

启动确认消息注明「模型目录与 CLI 已通过，Worker 待首个真实任务验证」。首个真实任务启动时核对回执中的实际配置、工作区路径与基线。

## 3. 阶段 1 开发、接力与新会话修复

所有本地命令均加 `--environment local`，提示词写入仓库外临时文件并通过 `--spec-file` 传入，记录回执中的 Run、Task、Dispatch、工作区选择器、路径、分支与基线 SHA；启动后结束本轮等待唤醒，不轮询。**通用约定**：从 Bot 或多仓库上下文执行任何 `new-child`（含开发与外审）时均须补 `--repo <精确仓库>`；`worker-start` 仅传 `--json`（不传 `--full`），退出码非 0 时先看回执 `failedStage` 与 `next`，按 `ORCA skills get orchestration --reference references/recovery-and-cleanup.md` 处理，不自行重跑。

- **并行新工单**（每批约 4 个，仅派发阻塞依赖已解除的工单，不用 `--deps` 自动解锁）：
  ```bash
  ORCA orchestration worker-start --environment local \
    --worktree new-child --name <ticket> --base-branch <INTEGRATION_BRANCH> \
    --agent <AGENT> --model <ORCA_MODEL> --effort <EFFORT> \
    --spec-file <PROMPT_FILE> --task-title '<ticket>' --json
  ```
  - `--setup` 按仓库规则选择；若仓库约定了特定工作树目录而 `new-child` 位置不符，先核实已有可识别工作区或报告用户，不自行修改 Orca 全局／项目配置。
  - 实现者动工前须核对工作区路径与基线，异常即停下报告，禁止自动 `git reset`。
- **跨端工单接力**：前一方的 `worker_done` **已结算**（提交与定向测试经编排者核实且不再写入）后，对**同一工作区**新起 Worker，传 `--worktree <精确选择器>`（省略 `--repo`、`--name`、`--base-branch`、`--setup` 等创建参数），由另一侧模型接力，最终由牵头侧跑通整张工单验收。
- **新会话修复**（内部预审、外部审查、全量测试及阶段 4 指定补修）：一律用 `worker-start` 开新 Task／新会话，**不用 `send` 续接旧会话**，也不用 `--terminal` 复用旧终端。**单写入者约束**：同一工作区同一时间只允许一个写入 Worker（多项修复要么串行在集成工作区执行，要么各自 `new-child --base-branch <INTEGRATION_BRANCH>` 并行后再串行合入；修复 Worker 运行期间编排者不在该工作区写入）。
- **核实与安全清理**：`worker_done --outcome succeeded` 仅表示汇报完成，不代表测试通过——编排者须用 `git` 核实提交 SHA 与定向测试证据后再串行合入集成分支。**清理仅限本次新建且无人使用的工单树**（绝不移除已有工作区、集成工作区或接力中的工作区）：先核对 `worker-release` 结果（`retained`/`release_pending` 亦可能返回退出码 0，须确认已释放），再执行 `ORCA worktree rm --environment local --worktree <精确选择器> --delete-branch --json` 并核对 `branchDeleteOutcome`（不用 `--force`）；若分支未被删除，在确认已合入集成分支后用 `git branch -d <分支名>` 清理，失败则报告残留。

## 4. 阶段 2 一次性只读审查工作树

- **建立**：每轮新建独立审查工作树，`--base-branch` 指向本轮受审提交 `<HEAD_SHA>`（若宿主机拒绝裸 SHA，记录并在受审提交建临时引用，或核实 PR 分支当前确为 `<HEAD_SHA>` 后再传），`--setup skip`：
  ```bash
  ORCA orchestration worker-start --environment local \
    --worktree new-child --name review-r<K> --base-branch <HEAD_SHA> --setup skip \
    --agent <AGENT> --model <ORCA_MODEL> --effort <EFFORT> \
    --spec-file <PROMPT_FILE> --task-title 'review-r<K>' --json
  ```
- **只读与结果回传**：spec 明确要求审查者先核对当前 `HEAD == <HEAD_SHA>` 与工作区干净，**仅允许写入仓库外专用输出目录（用于按规则生成本次结果文件）及仓库外临时目录（用于复现脚本与临时产物）**，严禁修改仓库代码、提交、推送、发评或执行 `ask`/`worker_done` 之外的 Orca 写操作。初次任务 spec 只指定输出目录与命名规则（如 `<REVIEW_DIR>/review-r<K>-<DISPATCH_ID>.md`），由 Worker 使用派发前言中的实际 Dispatch ID 生成唯一结果文件，编排者按本次实际 Dispatch ID 验收（避免 `--retry-of` 复用原任务正文时覆盖旧报告）。第 1 轮须输出完整发现清单与全部工单测试质量对照表，第 2–3 轮输出增量发现与增量测试专项结论；`worker_done` 正文附实际结果文件路径与固定结束状态行（不以截断的 `worker-read` 作为权威结果）。
- **核查后重试与补审**：先按 `external-review.md` 第 1 节完成四项核查确认无越权改动，再决定是否补审（重试与补审合计最多一次）：
  - 原 Dispatch 失败（`failed`/`exited`/`lost`）：先跑 `worker-show` 确认进程已退出且安全后，仅用原 `--task` 与 `--retry-of`（`--task` 与 `--spec-file` 互斥，不再传 `--spec-file`），并**显式指定新的 `--worktree new-child`、`--base-branch <受审引用>`、`--setup skip`**（禁止复用旧工作区；新 Dispatch ID 自动生成新结果文件）；
  - 原 Task 已 `succeeded` 但报告无效（缺状态行、缺专项结论或范围错误）：不得用 `--retry-of`，另开一次新审查任务（新 `--spec-file`、新 `new-child` 与新结果文件）；
  - 发生越权改动或 `liveness` 为 `unverifiable`：保留现场、不重试、直接上报。
- **清理**：仅限本次新建且四项核查通过、确认无人使用的审查树。先核对 `worker-release` 释放状态，再执行 `ORCA worktree rm --environment local --worktree <精确选择器> --delete-branch --json`（不用 `--force`）。若审查分支未被删除，核对分支名与指向严格等于 `<HEAD_SHA>` 后尝试 `git branch -d <审查分支>`，删除失败则报告残留（不自动 `-D`）；若建立时创建过临时引用，一并删除并核实。
