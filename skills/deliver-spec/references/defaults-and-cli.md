# 默认模型配置、CLI 命令与实现者清单

本文件是 `deliver-spec` 默认角色配置的唯一来源，换模型只改第 1 节的表格。所有命令与探活均从**本次生效配置**动态填入参数；Orca Worker 执行与探活规则见 [`orca-worker.md`](orca-worker.md)。

## 1. 默认角色配置表

| 角色 | Orca Worker 参数（`--agent` / `--model` / `--effort`） | 外部 CLI 参数（CLI / `<MODEL>` / `<EFFORT>`） | 权限 | 说明 |
|---|---|---|---|---|
| 后端实现 | `codex` / `gpt-6.3-astra` / `ultra` | `codex` / `gpt-6.3-astra` / `ultra` | Worker 随 Orca 设置；CLI 跳过 | `ultra` 会自动派生子任务，多工单并行时用量增加；启动确认时可临时改为 `max` |
| 前端实现 | `antigravity` / `gemini-4-neon` / `high` | `agy` / `gemini-4-neon-high` / `high` | Worker 随 Orca 设置；CLI 跳过 | 需配合 `frontend-design` 并留运行证据 |
| 外部审查 | `antigravity` / `gemini-4-carbon` / `high` | `agy` / `gemini-4-carbon-high` / `high` | Worker 随 Orca 设置；CLI 跳过 | 单模型外部审查（准则与核查见 [`external-review.md`](external-review.md)） |
| 独立验收测试 | 默认关闭 | 默认关闭 | — | 开启条件见主文件阶段 1 第 4 步；开启时须明确模型与档位，且与外部审查区分模型 |

- **模型 ID 差异**：Orca 目录中 `antigravity` 模型 ID **不含档位后缀**（如 `gemini-4-neon`、`gemini-4-carbon`），而 `agy` CLI 模型 ID **自带档位后缀**（如 `gemini-4-neon-high`、`gemini-4-carbon-high`）且必须与 `--effort` 一致；临时换模型时须分别按目标入口核对目录，不要靠字符串拼接。
- **独立性检查**：独立性按模型本身判定（如 `gemini-4-neon` 与 `gemini-4-carbon` 视为不同模型，同一模型仅换档位仍算同一模型）。启动确认中临时覆盖模型后，仍须核对外部审查与实际作者、独立验收者（若开启）均为不同模型。

## 2. 本机已验证的非交互外部 CLI 命令模板

非 Orca 环境（纯终端）或探活时使用。所有长提示词均先写入仓库外临时文件 `<PROMPT_FILE>`，再从文件传入，避免 shell 展开反引号或 `$()`，也防止 `codex` 等待标准输入。较长的规格正文与修订传链接或仓库外文件路径由模型自行读取；长任务在后台运行，避免触发工具前台超时。**每次尝试均使用全新 `<RESULT_FILE>` 路径**，外部 CLI 只读任务不得让模型自行写入该路径，统一由下方 `-o` 或 stdout 重定向保存。

### Codex
```bash
codex exec -m <MODEL> -c model_reasoning_effort="<EFFORT>" \
  --dangerously-bypass-approvals-and-sandbox \
  -o <RESULT_FILE> - < <PROMPT_FILE>
```

### Antigravity CLI（`agy`）
必须传完整 CLI 模型 ID（含档位后缀）且与 `--effort` 匹配；`-p=` 必须紧跟提示词且重定向 `< /dev/null`：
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

## 3. 外部 CLI 可用性探活

向用户展示启动确认前（以及用户在确认中更换模型后），用第 2 节命令模板对**本轮实际用到的每个去重 `(CLI, MODEL, EFFORT)` 组合**并行运行一次最小探活（`<PROMPT_FILE>` 内容为 `只回复 OK`）：
- 退出码非 0、超时、或最终回复去除首尾空白后不等于 `OK`：区分原因并停下汇报，不自行换模型或降级。
- Orca Worker 模式下还须按 `orca-worker.md` 第 2 节先核对 Orca 运行时与模型目录。

## 4. 实现者提示词清单（Worker 与 CLI 共用）

启动实现者（无论 Orca Worker 还是外部 CLI）时，提示词必须包含：
1. **任务类型与上下文**：明确本次属于「新工单 / 跨端接力 / 集成后修复」，给出规格链接、已发布 `## 规格修订` 评论链接、工单编号或待修问题清单与验收条件、工作区路径与预期基线分支/提交。
2. **基线与开发纪律**：动工前先核对当前工作区路径与预期基线一致（异常即停下报告，禁止自动重置）；读取 `~/.agents/skills/tdd/SKILL.md`，规格已列或编排者已确认的测试切入点可直接使用，需新增时先停下报告编排者，等其确认后再继续；遵循 `codebase-design`、`less-is-more`（按其优先删减顺序精简冗余防护，保留项目/规格/操作必需保护；测试范围与全量门禁仍以本流程与 `tdd` 为准）及相关 `principle-*`；前端工单另读 `frontend-design` 并保留运行证据（截图存仓库外目录，操作步骤写进汇报）。
3. **测试范围**：开发与修复期只运行本次新增或修改的定向测试，不跑全量（行为缺陷修复须提供「先红后绿」证据；证据不足的疑似缺陷按 `external-review.md` 第 3 节先写复现测试验证，未复现或未获编排者授权不得修改实现代码，也不得将试验性测试留在集成分支）。
4. **收尾约束**：
   - 新工单或跨端接力完成前，将集成分支最新提交合入本工单分支并确认定向测试通过（集成后直接在集成分支修复时勿合入自身、勿新建分支）；
   - 不推送远端、不创建或修改 PR。
5. **固定结束状态行**（CLI 输出或 Worker `worker_done` 正文最后一行）：
   - `实现完成 | 提交：<HEAD_SHA> | 定向测试：通过（<命令与摘要>）`
   - `未复现 | 原因：<测试与现象>`（仅用于待复现的疑似行为缺陷）
   - `实现受阻 | 原因：<具体原因>`
