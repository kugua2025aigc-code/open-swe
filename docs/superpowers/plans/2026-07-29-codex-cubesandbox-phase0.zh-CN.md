# CubeSandbox 上的 Codex CLI：Phase 0 实施计划（简体中文对应版）

> **面向 Agent 执行者：** 必须使用 `superpowers:subagent-driven-development`（推荐）或 `superpowers:executing-plans`，按任务逐项执行。所有步骤均使用 `- [ ]` 复选框跟踪。

**目标：** 建成面向单团队、1–3 个仓库的 GitHub Issue 试点：Open SWE 必须先获得与摘要绑定的计划审批，才能在全新的 CubeSandbox 执行沙箱中运行 Codex CLI 0.145.0 + `glm-5.2`，最后只创建带真实观测证据的 Draft PR。

**架构：** 现有 Slack、Linear、PR Comment、Reviewer、Analyzer 路径保持不变。只有显式启用且在白名单内的 GitHub Issue 仓库进入两个新的持久化 Graph：只读的 `DeepAgentPlanner` Planning Stage，以及审批后运行 `CodexCliRunner` 的 Execution Stage。复用现有 LangGraph dispatch/store、静态 Sandbox Factory、E2B Adapter、Plan Dashboard、GitHub 权限检查和独立 Reviewer。

**技术栈：** Python 3.11/3.12、LangGraph、Deep Agents、FastAPI、兼容 E2B API 的 CubeAPI、Codex CLI 0.145.0、GitHub REST API、pytest、ruff、basedpyright。

**版本说明：** [英文实施计划](./2026-07-29-codex-cubesandbox-phase0.md)是规范版本，本文件是逐任务对应的简体中文执行导航。代码、JSON Schema、测试样例和命令不重复翻译，以英文文件中的同名任务为唯一代码事实，避免双份代码块发生漂移；本文件完整保留范围、文件、顺序、验证标准和提交边界。

---

## 交付边界

- 规范设计为 `docs/superpowers/specs/2026-07-29-codex-cubesandbox-runner-design.md`。
- `PHASE0_GITHUB_ISSUES_ENABLED=false` 时，现有行为完全不变。
- 开启 Phase 0 后必须显式配置仓库、Planning/Execution Template、Planner/Runner/Sandbox Binding 和 Codex 参数；缺失即启动失败。
- `TaskSpec` 不包含 `planner_type`、`runner_type`、`sandbox_type` 或 `workflow_profile`。
- Planning 和 Execution 使用不同 Sandbox ID；审批不会把 Planning Sandbox 变成编码工作区。
- Phase 0 不做 CI 自动修复，也不自动重跑整个 Codex Coding Run。
- Agent 自述不算验证证据；Open SWE 当前总是 Success 的 Reviewer Check 不算 Required Check。
- 只创建 Draft PR；Agent 无权 Ready、Merge 或 Deploy。
- 不增加动态插件发现、Marketplace、通用 Plugin SDK、Claude Code/Daytona 空适配器或自动 Fallback。

## 文件职责

| 文件 | 职责 |
|---|---|
| `agent/phase0/models.py` | 不可变契约、Canonical 序列化、Digest、审批校验、失败分类 |
| `agent/phase0/config.py` | 部署级静态 Binding、启动校验、Configuration Digest |
| `agent/phase0/store.py` | Task、Plan、Approval、Run、Evidence 的 LangGraph Store 薄适配 |
| `agent/phase0/admission.py` | 带版本的 GitHub Issue Template 解析和 Low-risk Admission |
| `agent/phase0/sandbox.py` | 按 Purpose 创建/重连、元数据键、Repo Bootstrap、Planning 只读能力 |
| `agent/phase0/planner.py` | `AgentPlanner` 契约和 `DeepAgentPlanner` |
| `agent/phase0/codex_cli.py` | `CodingRunner` 契约、Preflight、Codex 命令、JSONL/Final Output 解析 |
| `agent/phase0/finalize.py` | 确定性的 Diff/Check/Commit/Push 和 EvidenceBundle |
| `agent/phase0/workflow.py` | Planning/Execution Stage、持久化状态迁移、失败分类 |
| `agent/graphs/phase0.py` | 两个 Phase 0 LangGraph Entrypoint |
| `agent/phase0/github_gate.py` | Required Checks 状态与独立 Reviewer 交接，不提供 Merge 能力 |

## Task 1：不可变契约与 Canonical Digest

**文件：**

- 新建 `agent/phase0/__init__.py`
- 新建 `agent/phase0/models.py`
- 新建 `tests/phase0/test_models.py`

- [ ] 按英文 Task 1 Step 1 写失败测试，覆盖 `TaskSpec` 无实现选择字段、字典顺序不影响 Digest、`ApprovalGrant` 六个安全字段全部绑定、`infra_failed` 与 `verification_failed` 不混淆。
- [ ] 运行 `uv run pytest -q tests/phase0/test_models.py`，确认先因 `agent.phase0` 不存在而失败。
- [ ] 按英文 Task 1 Step 3 落地 `SandboxPurpose`、`RunStatus`、`TaskSpec`、`PlanArtifact`、`ApprovalGrant`、`RunRequest`、`RunResult`、`EvidenceBundle`、`canonical_digest()` 和 `validate_approval()` 的完整代码。
- [ ] 运行 `uv run pytest -q tests/phase0/test_models.py && uv run ruff check agent/phase0/models.py tests/phase0/test_models.py`，必须全部通过。
- [ ] 提交：`git commit -m "feat: add phase0 workflow contracts"`。

## Task 2：部署 Binding、启动校验与 Artifact Store

**文件：**

- 新建 `agent/phase0/config.py`
- 新建 `agent/phase0/store.py`
- 修改 `agent/api/app.py:17-24`
- 新建 `tests/phase0/test_config.py`
- 新建 `tests/phase0/test_store.py`

- [ ] 写失败测试：Phase 0 只接受 `deepagents + codex_cli + e2b`；仓库列表必须显式配置；Configuration Digest 不得包含 `E2B_API_KEY`；未支持的 Runner/Sandbox 必须启动失败。
- [ ] 写 Store Round-trip 测试：Namespace 固定为 `['phase0', kind]`；审批和运行记录的 Store 异常必须向上抛出，不能 Fail-open。
- [ ] 运行 `uv run pytest -q tests/phase0/test_config.py tests/phase0/test_store.py`，确认模块缺失失败。
- [ ] 按英文 Task 2 Step 3 实现 `Phase0Config.from_env()`、`configuration_json`、`configuration_digest`、`put_record()`、`get_record()`，并在 FastAPI lifespan 中调用启动校验。禁用模式不得要求任何 Phase 0 环境变量。
- [ ] 运行 `uv run pytest -q tests/phase0/test_config.py tests/phase0/test_store.py tests/sandbox`，必须通过。
- [ ] 提交：`git commit -m "feat: validate phase0 deployment binding"`。

## Task 3：Fail-closed GitHub Issue Admission 与 TaskSpec 持久化

**文件：**

- 新建 `agent/phase0/admission.py`
- 修改 `agent/webhooks/github_routes.py:34-114`
- 修改 `agent/webhooks/github.py:870-1017`
- 新建 `tests/phase0/test_admission.py`
- 修改 `tests/github/test_github_issue_webhook.py`

- [ ] 使用英文 Task 3 给出的 `<!-- open-swe-task:v1 -->` 模板写 Parser 测试，覆盖 Marker、`Risk: low`、Problem、唯一的 `[AC-*]`、Constraints 和 Source Digest。
- [ ] 写 Route 测试：开启 Phase 0 后，非白名单 Repo、Issue Comment、非法模板均不得调度；合法 Issue 只能调度 `phase0_planner`，不能进入当前 `agent` Coding Path。
- [ ] 运行 `uv run pytest -q tests/phase0/test_admission.py tests/github/test_github_issue_webhook.py -k 'phase0 or admission'`，确认失败。
- [ ] 按英文 Task 3 Step 3 实现纯标准库 Parser、显式 Repo Admission、TaskSpec/Configuration Digest/`RECEIVED` 状态持久化和 `phase0_planner` Dispatch。
- [ ] Issue Title/Body 变化时生成新 TaskSpec、清除旧 Approval 并重新 Planning；禁止复用旧审批。
- [ ] 运行 `uv run pytest -q tests/phase0/test_admission.py tests/github/test_github_issue_webhook.py`，现有 Webhook 回归测试也必须通过。
- [ ] 提交：`git commit -m "feat: admit structured phase0 github issues"`。

## Task 4：按 Purpose 管理 E2B 生命周期与 Planning 只读能力

**文件：**

- 修改 `agent/utils/sandbox.py:34-62`
- 修改 `agent/integrations/e2b.py:7-46`
- 新建 `agent/phase0/sandbox.py`
- 新建 `tests/phase0/test_sandbox.py`
- 修改 `tests/sandbox/test_sandbox_recovery.py`

- [ ] 写测试证明 `ReadOnlyPlanningCapability` 只允许 Read/Search，Write、Raw Execute、Commit、Push 都抛 `PermissionError`。
- [ ] 写测试证明 Planning 与 Execution Sandbox ID 不同；Execution 必须新建；重连按已记录 ID，不能按当前 Template 静默重建。
- [ ] 运行 `uv run pytest -q tests/phase0/test_sandbox.py tests/sandbox/test_sandbox_recovery.py`，确认失败。
- [ ] 给现有 `create_sandbox`/E2B Factory 增加显式 `SandboxCreateRequest`；New Create 根据 Purpose 选 Template，Reconnect 只使用 ID。
- [ ] 按英文 Task 4 Step 3 实现 `planning_sandbox_id`、`execution_sandbox_id`、路径越界保护和只读能力。
- [ ] Control Plane 在交给 Planner 前用固定、正确 Quote 的 Git 命令 Clone/Fetch/Checkout Base SHA；不传 Issue 文本，不给 GitHub 写凭证，并核对 `HEAD == base_sha`。
- [ ] 运行 `uv run pytest -q tests/phase0/test_sandbox.py tests/sandbox`，必须通过。
- [ ] 提交：`git commit -m "feat: separate planning and execution sandboxes"`。

## Task 5：DeepAgentPlanner 与 Durable Planning Graph

**文件：**

- 新建 `agent/phase0/planner.py`
- 新建 `agent/phase0/workflow.py`
- 新建 `agent/graphs/phase0.py`
- 修改 `agent/dashboard/plan_store.py:65-100`
- 修改 `langgraph.json:5-11`
- 新建 `tests/phase0/test_planner.py`
- 新建 `tests/phase0/test_planning_workflow.py`

- [ ] 写测试证明 Planner 收到 TaskSpec、Base SHA、Planning Sandbox Ref 和 Budget；只暴露 Read/Search；Plan Digest 对应实际发布 Markdown；终态为 `WAITING_FOR_APPROVAL`；没有创建 Execution Sandbox，也没有调用 Runner。
- [ ] 运行 `uv run pytest -q tests/phase0/test_planner.py tests/phase0/test_planning_workflow.py`，确认失败。
- [ ] 按英文 Task 5 Step 3 实现 `PlanRequest`、`AgentPlanner`、`PlannerOutput`、`ReadOnlyAgentInvoker` 和 `DeepAgentPlanner`。
- [ ] Production Invoker 只注册由 Planning Sandbox 支撑的 Read/Search Tool；Scratch 使用 State Backend；不得把 Sandbox 作为通用 Shell Backend，不得暴露 Execute、Write/Edit/Delete、GitHub、PR 或 `approve_plan`。
- [ ] 实现 `run_planning_stage`，保存 PlanArtifact、调用现有 Plan Store 发布 Ready 状态并持久化 `WAITING_FOR_APPROVAL`。Provider/Bootstrap 故障只能分类为 `INFRA_FAILED`。
- [ ] 在 `langgraph.json` 注册 `phase0_planner` 和 `phase0_execution`，不修改现有 Graph。
- [ ] 运行 `uv run pytest -q tests/phase0/test_planner.py tests/phase0/test_planning_workflow.py tests/agent/test_plan_review.py`，必须通过。
- [ ] 提交：`git commit -m "feat: add mandatory read-only planning stage"`。

## Task 6：仓库授权、Digest-bound Approval

**文件：**

- 新建 `agent/phase0/approval.py`
- 修改 `agent/dashboard/plan_api.py:183-218`
- 修改 `agent/tools/approve_plan.py:34-72`
- 新建 `tests/phase0/test_approval.py`
- 修改 `tests/agent/test_plan_review.py`

- [ ] 写测试：Thread Owner 只有 Read 权限不能审批；非 Owner 的 Repo Maintainer 可以审批；GitHub 权限查询失败必须拒绝；Grant 必须绑定 TaskSpec/Plan/Base/Config/Policy；任一变化均阻断 Execution。
- [ ] 写测试证明 Dashboard Approval 调度 `phase0_execution`，而不是把现有 Deep Agent 从 Plan Mode 切到 Coding；Phase 0 的模型 Tool Approval 必须明确拒绝。
- [ ] 运行 `uv run pytest -q tests/phase0/test_approval.py tests/agent/test_plan_review.py -k 'approval or phase0'`，确认当前 Owner-only 行为导致失败。
- [ ] 按英文 Task 6 Step 3 复用 `has_repo_write_permission()` 实现 `authorize_and_build_grant()`，原子保存 Grant 后才写 `APPROVED` 并 Dispatch Execution。
- [ ] 非 Phase 0 Thread 保留现有 Owner Approval 行为。
- [ ] 运行 `uv run pytest -q tests/phase0/test_approval.py tests/agent/test_plan_review.py`；Playwright 若环境不可用必须单独记录，不能声称通过。
- [ ] 提交：`git commit -m "feat: bind phase0 approval to repository authority"`。

## Task 7：CodexCliRunner、Preflight、Bounded Artifact 与失败分类

**文件：**

- 新建 `agent/phase0/codex_cli.py`
- 新建 `agent/phase0/runner-final-schema.json`
- 新建 `tests/phase0/test_codex_cli.py`

- [ ] 写 Command 测试，固定包含 `--json`、`--ephemeral`、`--color never`、`--output-schema`、`--output-last-message`、`--cd`、`--dangerously-bypass-approvals-and-sandbox` 和末尾 stdin `-`。
- [ ] 写边界测试：Task/Plan 写入固定 Input File，绝不插入 Shell Command；Version Mismatch 在 Coding 前失败；Timeout 为 `budget_exceeded`；Sandbox/Network 故障为 `infra_failed`；非零退出、Malformed/Truncated JSON 为 `execution_failed`。
- [ ] 运行 `uv run pytest -q tests/phase0/test_codex_cli.py`，确认失败。
- [ ] 按英文 Task 7 Step 3 实现 `CodingRunner`、`codex_command()`、`render_runner_prompt()`、`parse_final_output()`、`CodexCliRunner.run()` 和完整 JSON Schema。
- [ ] Dedicated `CODEX_HOME` 中只生成非 Secret 配置；API Key 只能由 CubeEgress/Environment 注入；禁止打印环境和解析后的 Secret。
- [ ] 运行 `uv run pytest -q tests/phase0/test_codex_cli.py && uv run ruff check agent/phase0/codex_cli.py tests/phase0/test_codex_cli.py && npx --yes basedpyright agent/phase0/codex_cli.py`，必须通过。
- [ ] 提交：`git commit -m "feat: run codex cli in phase0 sandbox"`。

## Task 8：审批门禁、确定性 Finalization、Evidence 与 Draft PR

**文件：**

- 新建 `agent/phase0/finalize.py`
- 修改 `agent/phase0/workflow.py`
- 修改 `agent/tools/open_pull_request.py:680-780`
- 新建 `tests/phase0/test_execution_workflow.py`
- 新建 `tests/phase0/test_finalize.py`
- 修改 `tests/github/test_open_pull_request.py`

- [ ] 用 Fake 写端到端单元测试：Missing/Stale Approval 不创建 Sandbox；Valid Approval 只创建一次 Execution Sandbox；重启按记录 ID 重连；Runner 只调用一次；Infra Failure 不开 PR、不下代码质量结论。
- [ ] 写 Finalization 测试：核对 Approved Base SHA；拒绝 `.github/workflows/` 或部署策略等 Forbidden Path；只采信真实 Check Exit Code；固定 Commit/Push；PR 永远 Draft，并引用一致的 TaskSpec、Plan、Evidence Digest。
- [ ] 运行 `uv run pytest -q tests/phase0/test_execution_workflow.py tests/phase0/test_finalize.py tests/github/test_open_pull_request.py -k 'phase0 or draft'`，确认失败。
- [ ] 按英文 Task 8 Step 3 实现路径校验、Merge-base、NUL 分隔 Changed Files、Forbidden Path、带 Timeout 的 Repo Verification、Bounded Artifact、Commit、Scoped Push 和 Head SHA 读取。
- [ ] 在每个外部副作用前后持久化状态和幂等字段，防止 Worker Recovery 重复 Commit、Push 或开 PR。
- [ ] 增加无 `draft` 参数的 `open_phase0_draft_pull_request(...)`，内部固定 `draft=True`；不改变非 Phase 0 通用 API。
- [ ] 运行 `uv run pytest -q tests/phase0/test_execution_workflow.py tests/phase0/test_finalize.py tests/github/test_open_pull_request.py tests/agent/test_dispatch.py`，必须通过。
- [ ] 提交：`git commit -m "feat: finalize phase0 runs with observed evidence"`。

## Task 9：Required Checks、独立 Reviewer、CubeAPI Smoke 与 Pilot Runbook

**文件：**

- 新建 `agent/phase0/github_gate.py`
- 修改 `agent/phase0/workflow.py`
- 新建 `tests/phase0/test_github_gate.py`
- 新建 `tests/integration_tests/test_cubesandbox_phase0.py`
- 新建 `docs/deployment/cubesandbox-codex-phase0.md`

- [ ] 写 Gate 测试：Required Check 必须记录 Name/App/Head SHA；Pending/Failed 不能进入 `READY_FOR_HUMAN`；Open SWE Informational Review Check 不能代替 Required Check；Reviewer 只收到 PR/Diff/Evidence Ref，不共享 Builder Messages 或 Hidden Reasoning。
- [ ] 运行 `uv run pytest -q tests/phase0/test_github_gate.py`，确认失败。
- [ ] 实现只返回 `WAITING_FOR_REQUIRED_CHECKS`、`READY_FOR_HUMAN` 或 `NEEDS_HUMAN` 的 Gate；不暴露 Ready/Merge/Deploy 操作。
- [ ] 显式 Dispatch 现有 Reviewer Graph 到独立 Thread，只传 Repo/PR/Head SHA/Evidence Ref；Required-check 判定不得使用当前 Always-success Reviewer Check。
- [ ] 增加仅在 `RUN_CUBESANDBOX_PHASE0_SMOKE=1` 时运行的 Remote CubeAPI Smoke Suite。
- [ ] Smoke 必须覆盖：Planning Create/Read/Search/Deny、PlanArtifact、Fresh Execution、Read/Write、`codex-cli 0.145.0`、`glm-5.2` 且不泄露 Key、No-change JSONL、Fixture Change、Worker Restart Reconnect、Timeout、Denied Egress、Invalid Credential、CubeAPI Outage、Destroy 与 Reconnect Failure。
- [ ] Application Integration 必须走 CubeAPI，不得用 `ssh my-sandbox` 代替。
- [ ] Runbook 必须写明 Template、Dedicated `CODEX_HOME`、非 Secret TOML、CubeEgress Policy、Secret Injection、Preflight、Required Checks、Rollback、Retention 和 20-task 指标。

## 完整本地门禁

- [ ] 运行：

```bash
uv run pytest -q tests/phase0 tests/github/test_github_issue_webhook.py tests/github/test_open_pull_request.py tests/agent/test_plan_review.py tests/agent/test_dispatch.py
uv run ruff check agent tests
uv run ruff format --check agent tests
npx --yes basedpyright agent tests
```

预期：全部通过。

- [ ] 只有在具备一次性远程凭证和 Fixture Repo 时运行：

```bash
RUN_CUBESANDBOX_PHASE0_SMOKE=1 uv run pytest -q -vv tests/integration_tests/test_cubesandbox_phase0.py
```

预期：12 个远程场景通过，并记录 Sandbox ID、时间、Template ID、CubeAPI Version、Codex Version、Model ID 和脱敏 Artifact Ref。

- [ ] 执行自检：

```bash
rg -n "T[B]D|T[O]DO|implement[ ]later" docs/superpowers/plans/2026-07-29-codex-cubesandbox-phase0.md agent/phase0
git diff --check
```

预期：实现产物无占位内容；核对所有类型与签名和 Task 1 一致，并确认英文计划中的 Design-spec Coverage Matrix 仍然准确。

- [ ] 提交 Task 9：`git commit -m "feat: gate phase0 handoff on repository checks"`。

## Pilot 启用前验收

- E2B Adapter 通过 Remote CubeAPI Smoke；若失败，必须先记录无法规避的具体兼容性差异，才能提出 CubeSandbox 专用 Provider。
- Planning 无法修改 Worktree、运行 Repo Script、获取 GitHub 写凭证、Commit、Push 或开 PR。
- Approval 来自 Repo Authorized Actor，任一 Bound Digest 变化都会使其失效。
- Worker Restart 后保留 Task State 和两类 Sandbox ID，且不会静默替换 Execution Sandbox。
- 100% PR 为 Draft，并引用 TaskSpec、PlanArtifact、EvidenceBundle。
- Infra Failure 不会变成 Verification/Code-quality Failure。
- Required Checks 与独立 Reviewer 可观测；Builder Prose 和 Informational Review Check 均不算 Required Evidence。
- Agent Credential 无法 Ready、Merge 或 Deploy。
- 在扩展到 3 个以上仓库前，先完成 20 个真实 Low-risk Task，测量接受率、返工时间、错误逃逸、Infra Failure Rate 和单任务成本。
