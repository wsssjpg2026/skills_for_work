# 非 Orca 纯终端 CLI 运行指南与真坑

仅在非 Orca 纯终端环境下读取本文件（不要运行裸 `orca`）。

## 1. 通用约束

- **提示词先写仓库外临时文件**：长提示词写入 `<PROMPT_FILE>` 再喂给 CLI，避免 shell 展开反引号或 `$()`，也防止 `codex` 卡在等待标准输入；较长的规格正文与修订传链接或仓库外文件路径由模型自行读取。
- **隔离与输出**：每次尝试使用全新 `<RESULT_FILE>` 路径（避免旧结果被当成新结果），只读审查由调用方通过 `-o` 或重定向保存结果，不让审查模型自行写该路径；长任务放后台运行避免前台超时。
- **工作树**：开发工单基于集成分支在约定目录建树，合入核实后仅清理本次新建的工单树与分支；每轮外审用 `git worktree add --detach <TMP_WT> <HEAD_SHA>` 建一次性游离头只读工作树，审完核查无异常后再 `git worktree remove <TMP_WT>`。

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
