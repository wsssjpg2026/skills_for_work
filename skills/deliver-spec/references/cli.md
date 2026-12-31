# 非 Orca 纯终端 CLI 运行指南与真坑

仅在非 Orca 纯终端环境下读取本文件（不要运行裸 `orca`）。

## 1. 启动检查与通用约束

- **启动检查（无 `OK` 探活）**：开工前仅用 `command -v` 检查所需 CLI 工具（如 `codex`、`agy`、`claude`、`git`、`gh`）可用，不运行模型 `OK` 探活；启动确认时注明命令行会跳过权限与沙箱确认。
- **必须先进入对应工作树再执行**：`git worktree add` 不会切换当前目录；运行下方命令前务必 `cd` 到本次任务的工作树并核对路径与 `HEAD`，避免在主 checkout 里带着跳过沙箱权限改代码。
- **仓库外绝对路径与隔离**：长提示词写入仓库外绝对路径 `<PROMPT_FILE>` 再传入（避免 shell 展开反引号/`$()`，也防止 `codex` 卡在等待标准输入）；每次尝试使用全新仓库外绝对路径 `<RESULT_FILE>`（只读审查由调用方 `-o` 或重定向保存，不让审查者及其子助手自行写该路径或修改仓库）；长任务放后台运行避免前台超时。
- **工作树管理**：开发工单基于集成分支建树，合入并核实后仅清理本次新建、已合入且无人使用的工单树与分支；每轮外审用 `git worktree add --detach <TMP_WT> <HEAD_SHA>` 建一次性游离头只读工作树，确认进程已退出且无越权改动后再 `git worktree remove <TMP_WT>`。

## 2. 本机已验证的非交互命令与模型名真坑

### Codex（后端默认）
```bash
codex exec -m <MODEL> -c model_reasoning_effort="<EFFORT>" \
  --dangerously-bypass-approvals-and-sandbox \
  -o <RESULT_FILE> - < <PROMPT_FILE>
```

### Antigravity CLI（`agy`，前端与外审默认）
- **模型名真坑**：`agy` CLI 的模型 ID **自带档位后缀**（如 `gemini-4-neon-high`、`gemini-4-carbon-high`），且必须与 `--effort` 一致。
- **`-p=` 必须紧跟提示词并接 `< /dev/null`**（防止挂起等待输入）：
```bash
agy --model <MODEL> --effort <EFFORT> --dangerously-skip-permissions \
  -p="$(cat <PROMPT_FILE>)" < /dev/null > <RESULT_FILE>
```

### Claude CLI（启动时覆盖为 Claude 模型时使用）
- **档位真坑**：最高档位为 `max`（无 `ultra`）：
```bash
claude -p --model <MODEL> --effort <EFFORT> --dangerously-skip-permissions \
  < <PROMPT_FILE> > <RESULT_FILE>
```
