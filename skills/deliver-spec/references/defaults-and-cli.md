# 默认模型配置、CLI 命令与实现者清单

本文件是 `deliver-spec` 默认角色配置的唯一来源，换模型只改第 1 节的表格。所有命令与探活均从**本次生效配置**动态填入 `<MODEL>`、`<EFFORT>`。

## 1. 默认角色配置表

| 角色 | 默认模型 ID | 默认档位 | 权限 | 说明 |
|---|---|---|---|---|
| 后端实现 | `gpt-6.3-astra` | `ultra` | 跳过 | `ultra` 会自动派生子任务，多工单并行时用量会增加；启动确认时可临时改为 `max` |
| 前端实现 | `gemini-4-neon-medium` | `medium` | 跳过 | 暂定默认值；需配合 `frontend-design` 并留运行证据 |
| 审查 1 | `gpt-6.3-astra` | `ultra` | 跳过 | 在一次性独立 worktree 运行，只输出结果（核查规则见 `external-review.md`） |
| 审查 2 | `gemini-4-carbon-low` | `low` | 跳过 | 暂定默认值；大型或高风险规格建议启动时临时换成 `gemini-4-carbon-high`（档位 `high`） |
| 顾问 | 双审查互当顾问 | 同审查 | 跳过 | 审查 1 提的问题交审查 2 新会话核实，反之亦然 |
| 独立验收测试 | 默认关闭 | — | — | 仅在规格 `Testing Decisions` 明确要求或启动时开启 |

- 审查方法路径固定为：`~/.agents/skills/code-review-from-claude/SKILL.md`。
- 注意：`agy` 的模型 ID 本身包含档位，修改 `agy` 档位时必须同步修改模型 ID 与 `--effort` 两列（否则会报冲突错误）。

## 2. 本机已验证的非交互 CLI 命令模板

所有长提示词均先写入仓库外临时文件 `<PROMPT_FILE>`，再从文件传入，避免 shell 展开反引号或 `$()`，也防止 `codex` 等待标准输入。对于较长的规格正文与修订，在提示词中传入链接或仓库外文件路径由模型自行读取（避免触发命令行参数长度上限）。长任务在后台运行，避免触发工具前台超时。

### Codex
```bash
codex exec -m <MODEL> -c model_reasoning_effort="<EFFORT>" \
  --dangerously-bypass-approvals-and-sandbox \
  -o <RESULT_FILE> - < <PROMPT_FILE>
```

### Antigravity CLI（`agy`）
必须传完整模型 ID（不可简写）且与 `--effort` 匹配；`-p=` 必须紧跟提示词且重定向 `< /dev/null`：
```bash
agy --model <MODEL> --effort <EFFORT> --dangerously-skip-permissions \
  -p="$(cat <PROMPT_FILE>)" < /dev/null > <RESULT_FILE>
```

### Claude CLI（启动时覆盖为 Claude 模型时使用）
最高档位为 `max`（无 `ultra`）：
```bash
claude -p --model <MODEL> --effort <EFFORT> --dangerously-skip-permissions \
  < <PROMPT_FILE> > <RESULT_FILE>
```

## 3. 启动前可用性探活

向用户展示启动确认前（以及用户在确认中更换模型后），用上述命令模板对**本轮实际用到的每个 `(CLI, MODEL, EFFORT)` 组合**并行运行一次最小探活（`<PROMPT_FILE>` 内容为 `只回复 OK`）：
- 退出码非 0、超时、或最终回复去除首尾空白后不等于 `OK`：区分原因并停下汇报，不自行换模型。

## 4. 外部 CLI 实现者提示词清单

通过外部 CLI 在独立 worktree 启动实现者时，提示词必须包含：
1. **任务上下文**：规格链接、已发布 `## 规格修订` 评论链接、本次工单编号与验收条件、工作树目录（按仓库约定，默认 `.agents/worktrees/<ticket>`）。
2. **基线与开发纪律**：先确认当前 worktree 基于集成分支最新提交；读取 `~/.agents/skills/tdd/SKILL.md`，按规格中已确认的测试切入点开发（需新增切入点时停下报告编排者）；遵循 `codebase-design`、`less-is-more` 及相关 `principle-*`；前端工单另读 `frontend-design` 并保留运行证据（截图存仓库外目录，操作步骤写进汇报）。
3. **测试范围**：只运行本次新增或修改的定向测试，不跑全量。
4. **收尾约束**：报告完成前将集成分支最新提交合入本分支并确认定向测试通过；不推送远端、不创建或修改 PR。
5. **固定结束状态行**（最后一行）：
   - `实现完成 | 提交：<HEAD_SHA> | 定向测试：通过（<命令与摘要>）`
   - `实现受阻 | 原因：<具体原因>`
