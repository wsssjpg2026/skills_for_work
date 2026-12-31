# Orca Worker 运行指南与真坑

仅在处于 Orca 会话时读取本文件。通用编排命令（`worker-start`、`worker-release`、`worktree rm`、`status` 与恢复流程）以同版本 `ORCA skills get orchestration` 及各子命令 `--help` 为准，本文件只记查不到或与默认不同的真坑（`ORCA` 为按 `orchestration` 技能解析出的可执行文件占位符）。

## 1. 就绪与目录核对

- 确认 `ORCA status --environment local --json` 就绪后走本文件；有 Orca 信号但连接异常时按 `orchestration` 恢复或停下报告，不静默降级为 CLI。
- **权限**：`worker-start` 无跳过权限参数，遵循用户在 Orca 中的新标签页设置（启动确认时注明「权限：随 Orca 设置」）。
- **模型目录核对（无 `OK` 探活）**：开工前运行 `ORCA agent models --environment local --agent <agent> --json` 核对本轮实际模型的 ID 和档位（默认后端 `--agent codex`，前端与外审 `--agent antigravity`）。`antigravity` 在 Orca 目录里的模型 ID **不含档位后缀**（如 `gemini-4-neon`、`gemini-4-carbon`），不要手工拼接后缀。

## 2. 派发、接力、外审与重试真坑

- **建子工作树必传 `--base-branch`**：`--worktree new-child` 默认从仓库默认分支切出，漏传不会报错但会丢掉已集成代码或审错提交；开发传集成分支，外审传受审提交（宿主机若拒绝裸 SHA，核实 PR 分支指向或建临时引用后再传）。Bot 或多仓库上下文补 `--repo <精确仓库>`。
- **修复一律开新会话**：内部预审、外部审查与全量失败的修复，必须用 `worker-start` 开新 Task/新会话，**不要按默认习惯用 `send` 续接旧会话**，也不用 `--terminal` 复用旧终端。
- **审查工作树与结果文件**：传 `--setup skip` 跳过重装依赖；明确限制审查者及其子助手只写入本次指定的仓库外输出/临时目录，不执行 `ask`/`worker_done` 之外的 Orca 写操作。**审查结果以仓库外结果文件为准，不以截断的 `worker-read` 输出为准**。
- **重试与补审真坑**：必须先确认原任务及进程已真正结束且无越权（存活不明时保留现场停报）。宿主 `--retry-of` 不传 `--worktree` 时会**默认复用旧工作树**，因此重试外审必须显式重新传入新的 `--worktree new-child --base-branch <受审提交> --setup skip`（并按 Dispatch ID 区分结果文件名防覆盖）；若原任务已 `succeeded` 但报告无效，不能用 `--retry-of`，应另开新 Task。

## 3. 安全清理真坑

- 先确认任务进程已结束（工单树还须确认提交已合入）且 `worker-release` 已真正释放（返回 0 仍可能是 `retained`/`release_pending`），再 `worktree rm --delete-branch` 且**不用 `--force`**；若分支残留，核实已合入或严格指向受审提交后再用 `git branch -d`（不自动 `-D`），失败则报告残留。
