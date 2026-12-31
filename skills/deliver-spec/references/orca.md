# Orca Worker 运行指南与真坑

仅在处于 Orca 会话时读取本文件。通用编排命令（`worker-start`、`worker-release`、`worktree rm`、`status` 与恢复流程）以同版本 `ORCA skills get orchestration` 及各子命令 `--help` 为准，本文件只记查不到或与默认不同的真坑（`ORCA` 为按 `orchestration` 技能解析出的可执行文件占位符）。

## 1. 环境判定与目录核对

- **绝不在非 Orca 的 Linux 纯终端运行裸 `orca`**（通常会启动系统读屏器）。只有存在会话信号（`ORCA_CLI_COMMAND`、`ORCA_AGENT_SESSION_ID` 或 `ORCA_TERMINAL_HANDLE` 非空）且 `ORCA status --environment local --json` 就绪时，才走本文件；有信号但连接异常时按 `orchestration` 恢复或停下报告，不静默降级为 CLI。
- **权限**：`worker-start` 无跳过权限参数，遵循用户在 Orca 中的新标签页设置（启动确认时注明「权限：随 Orca 设置」）。
- **模型目录核对（无 `OK` 探活）**：开工前运行 `ORCA agent models --environment local --agent <agent> --json` 核对本轮实际模型的 ID 和档位。`antigravity` 在 Orca 目录里的模型 ID **不含档位后缀**（如 `gemini-4-neon`、`gemini-4-carbon`），不要手工拼接后缀。

## 2. 派发、接力与修复真坑

- **建子工作树必传 `--base-branch`**：`--worktree new-child` 默认从仓库默认分支切出，漏传不会报错但会丢掉已集成代码或审错提交；开发传集成分支，外审传受审提交（宿主机若拒绝裸 SHA，核实 PR 分支指向或建临时引用后再传）。
- **Bot 或多仓库上下文必补 `--repo <精确仓库>`**（复用已有工作区时省略 `--repo`、`--name`、`--base-branch`、`--setup` 等创建参数）。
- **修复一律开新会话**：内部预审、外部审查与全量失败的修复，必须用 `worker-start` 开新 Task/新会话，**不要按默认习惯用 `send` 续接旧会话**，也不用 `--terminal` 复用旧终端。
- **跨端接力**：前一方 `worker_done` 经编排者核实提交与定向测试后，再对同一工作区起另一侧的新 Worker，同一时间只允许一个写入者。
- **审查工作树**：传 `--setup skip` 跳过重装依赖；明确限制审查者只写入本次指定的仓库外输出/临时目录，不执行 `ask`/`worker_done` 之外的 Orca 写操作。重审或重试按 `orchestration` 规则换新工作树（`--task` 与 `--spec-file` 互斥，重用原任务时按 Dispatch ID 区分结果文件名防覆盖）。

## 3. 核实与安全清理

- **`worker_done --outcome succeeded` 不等于测试通过**：合入前必须用 `git` 核实提交 SHA 与定向测试结果。
- **安全清理**：只清理本次新建且无人使用的工单/审查树（绝不删已有工作区或集成分支）。先确认 `worker-release` 已真正释放（返回 0 仍可能是 `retained`/`release_pending`），再 `worktree rm --delete-branch` 且**不用 `--force`**；若分支残留，核实已合入或严格指向受审提交后再用 `git branch -d`（不自动 `-D`），失败则报告残留。
