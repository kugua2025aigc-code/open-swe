# CubeSandbox 上的 Codex CLI Runner：Phase 0 设计

**状态：** 提交用户审核
**日期：** 2026-07-29
**上层意图：** [内部编码智能体平台](../../vision/internal-coding-agent-platform.zh-CN.md)
**目标分支：** `feat/codex-cubesandbox`
**源码基线：** `f2dc7cd`
**规范说明：** 本文是英文原稿的简体中文对应版本；出现歧义时以英文原稿为准。

## 1. 目标

增加一条生产最小、由 GitHub issue 触发的路径：Open SWE 保持为可信控制面，调用可替换的
`AgentPlanner`，并且只有仓库授权 Approver 批准精确 Plan 和已解析配置后，才调用可替换的
`CodingRunner`。结果始终为 Draft PR，并继续受仓库 Required Checks 和人工合并约束。

Phase 0 只验证一个部署 Binding：`DeepAgentPlanner`、`CodexCliRunner`，以及指向 CubeSandbox
的现有 E2B Provider。Contract 保持可替换，但不增加逐任务 `workflow_profile`、动态插件系统
或未使用的替代 Adapter。如果现有 E2B Provider 通过 CubeAPI 兼容性测试，就不得创建
CubeSandbox 专用 Provider。

## 2. Phase 0 范围

- 单组织、单团队和一至三个 Allowlist 仓库。
- GitHub issue 是唯一度量入口。
- 只有符合仓库结构化模板的 Issue 才能进入。
- 只有低风险任务进入自动 Runner 路径。
- 修改仓库前强制 Plan 审批。
- Planning 使用只读 Planning Sandbox；Coding 只有在审批后才获得全新的可写 Execution Sandbox。
- `DeepAgentPlanner` 是 Phase 0 唯一的 `AgentPlanner` 实现。
- CubeSandbox 内的 `CodexCliRunner` 是 Phase 0 唯一的 `CodingRunner` 实现。
- 部署模板固定 Codex CLI `0.145.0`。
- 默认模型通过阿里云 OpenAI-compatible 地址使用 `glm-5.2`。
- Reasoning Effort 默认为 `xhigh`。
- PR 只能为 Draft；Agent 不能 Merge 或 Deploy。

### 非目标

- 实现 Claude Code。
- 通用 Runner Plugin Marketplace。
- 动态插件发现或通用插件 SDK。
- 逐任务 Workflow Profile 或任意 Planner/Runner/Sandbox 组合。
- 多租户隔离、配额和计费。
- 自动 Merge 或 Deploy。
- 替代 GitHub Actions 或仓库 CI。
- Phase 0 自动修复 CI；一次有界修复属于 Phase 1。
- 除消费 Evidence 所必需的改动外，不重构 Reviewer 或 Analyzer Graph。

## 3. 源码确认的基线

本设计基于以下当前仓库事实：

| 能力 | 当前支持 | 源码确认的差距或复用动作 |
|---|---|---|
| GitHub Issue 入口 | 可复用 | Webhook 校验和 Issue 路由已经存在；Admission 仍缺少 `TaskSpec`、Template Version 和 Risk 校验。 |
| Repository Allowlist | 部分支持 | [`_is_repo_allowed`](../../../agent/webhooks/common.py#L565) 在两个 Allowlist 都为空时 Fail-open；试点必须 Fail-closed。 |
| Planning UI 和 Store | 部分支持 | Plan Store、Comment 和 Approval 已存在，但 [`agent/server.py`](../../../agent/server.py#L978) 中的 Plan Mode 可选且由模型选择。 |
| 只读 Planning | 不足 | [`agent/server.py`](../../../agent/server.py#L528) 中 Plan Mode 仍暴露 `execute`，并依赖 Prompt 约束不修改；需要策略强制的 Planning Sandbox。 |
| Approval Identity | 不足 | [`approve_plan`](../../../agent/tools/approve_plan.py#L34) 校验 Thread Owner，而不是 Repository Approver，也没有绑定 Plan Digest。 |
| Sandbox Provider | 可复用 | [`agent/utils/sandbox.py`](../../../agent/utils/sandbox.py#L12) 已有由 `SANDBOX_TYPE` 选择的静态 Provider Registry。 |
| E2B 集成 | 兼容性候选 | [`agent/integrations/e2b.py`](../../../agent/integrations/e2b.py#L11) 支持 Create、Template 和 Reconnect；必须通过远程 CubeAPI Smoke Test。 |
| Sandbox Recovery | 可复用 | 每个 Thread 的 Sandbox Identity 会持久化，并可在进程重启后重连。 |
| Planner 抽象 | 缺失 | 主路径直接通过 `create_deep_agent` 组装；没有 `AgentPlanner` Contract 或 Registry。 |
| Coding Runner 抽象 | 缺失 | [`agent/server.py`](../../../agent/server.py#L1020) 中主路径直接通过 `create_deep_agent` 组装；没有 `CodingRunner` Contract 或 Codex CLI 路径。 |
| Draft PR | 部分支持 | [`open_pull_request`](../../../agent/tools/open_pull_request.py#L748) 默认 Draft，但接受 `draft=False`；试点必须移除该选择。 |
| 独立 Reviewer | 部分支持 | [`langgraph.json`](../../../langgraph.json#L5) 注册了独立 Reviewer Graph，但 [`agent/utils/github_checks.py`](../../../agent/utils/github_checks.py#L156) 发布的 Check 仅供参考且始终 Success。 |
| Budget 和 Evidence | 部分支持或缺失 | 已有 Model-call 和 Timeout 控制，但缺少逐任务 Cost Limit、`RunResult`、`EvidenceBundle` 和目标 Failure Taxonomy。 |

CubeSandbox 官方示例通过 `E2B_API_URL`、API Key 和 Template ID 配置 E2B-compatible Endpoint。
源码兼容性使 Provider 复用成为最小设计，但只有 Integration Smoke Suite 才能把该假设升级为
受支持配置。

## 4. 架构决策

### D1. 保持 Open SWE 为控制面

Open SWE 继续负责 Webhook 鉴权、Repository Allowlist、Task/Plan 状态、Sandbox 生命周期、预算、
失败分类、审计记录、Evidence 收集和 PR 策略。Phase 0 编码 Loop 不在 Open SWE 中运行。

### D2. 分离三个可替换能力

控制面依赖 `AgentPlanner`、`CodingRunner` 和现有 Sandbox Provider Contract。静态启动配置只
解析每个实现一次；Orchestration Code 不按实现名称分支。Phase 0 只暴露一个受支持 Binding：

```text
AgentPlanner    -> DeepAgentPlanner
CodingRunner    -> CodexCliRunner
SandboxProvider -> 现有 E2B Provider -> CubeSandbox
```

系统不会自动回退到当前进程内编码路径。Claude Code、替代 Planner 和 Daytona 是未来实现，
不是 Phase 0 Scaffolding。

### D3. 分离 Planning 和 Execution Sandbox

Planning 需要仓库上下文，因此控制面在审批前创建只读 Planning Sandbox。它可以 Clone、Fetch
和 Search Repository，也可以在目标 Worktree 外写 Plan/Log Artifact。它不能修改 Worktree、
执行不可信仓库脚本、接收 GitHub 写凭证、Commit、Push 或创建 PR。

有效审批后，Planning Sandbox 不再用于 Coding。控制面按批准的 Base SHA 创建全新的可写
Execution Sandbox，防止 Planning 阶段状态静默变成已批准的仓库修改。

### D4. 优先复用现有 E2B Provider

预期的 CubeSandbox 配置为：

```bash
SANDBOX_TYPE=e2b
E2B_API_URL=https://<cube-api-host>
E2B_API_KEY=<control-plane-secret>
PLANNING_SANDBOX_TEMPLATE=<read-only-planning-template-id>
EXECUTION_SANDBOX_TEMPLATE=<codex-template-id>
```

只有当某个具体且有文档记录的不兼容无法在不改变 E2B Cloud 行为的前提下修复时，才增加
`cubesandbox` Provider。

### D5. Planning 和 Approval 是控制面能力

Open SWE 在只读策略下调用配置的 `AgentPlanner` 并发布 `PlanArtifact`。Approval 仍是控制面
职责，不是 Planner 能力。仓库授权 Approver 批准精确的 TaskSpec、Plan、Base SHA、已解析配置
和 Policy Version 之前，不启动任何编码进程；任务进入执行阶段由 Approval 决定，而不是模型。

### D6. 确定性系统负责不可逆步骤和证据步骤

Codex 修改 Sandbox 工作区。Sandbox-side Wrapper 运行 Checks，并通过 CubeEgress 注入的 Scoped
Credential Commit 和 Push Task Branch。随后 Open SWE 校验并收集 `RunResult` 和
`EvidenceBundle`，创建 Draft PR，并记录不可变引用。GitHub Required Checks、独立 Reviewer 和
人工保留 Merge 权限。

## 5. 组件模型

```mermaid
flowchart TD
    Issue["结构化 GitHub issue"] --> Admission["Admission 和 TaskSpec"]
    Admission --> PlanningSandbox["只读 Planning Sandbox"]
    PlanningSandbox --> Planner["AgentPlanner: DeepAgentPlanner"]
    Planner --> Approval["PlanArtifact 和 Repository Approval"]
    Approval --> Budget["Approval Digest、Budget 和 Timeout Gate"]
    Budget --> E2B["通过 E2B Provider 创建全新的 Execution Sandbox"]
    E2B --> Cube["CubeSandbox MicroVM"]
    Cube --> Codex["CodingRunner: 使用 glm-5.2 的 CodexCliRunner"]
    Codex --> Workspace["Repository、Shell、Tests、Commit、Push"]
    Workspace --> Evidence["Open SWE 收集 RunResult 和 EvidenceBundle"]
    Evidence --> Draft["Draft PR"]
    Draft --> Checks["GitHub Required Checks"]
    Checks --> Reviewer["独立 Reviewer"]
    Reviewer --> Human["人工 Merge 决策"]
```

### 5.1 Admission 和 `TaskSpec`

Admission 校验 Webhook、Actor、Organization、Repository Allowlist、Issue Template Version 和
Low-risk 分类，并实体化不可变 Task Record：

```text
TaskSpec
  task_id
  repository              # owner/name
  issue_number
  issue_url
  requested_by
  title
  problem_statement
  acceptance_criteria[]   # 稳定 Criterion ID 和文本
  constraints[]
  risk_level              # Phase 0 只接受 low
  created_at
  source_digest
```

`TaskSpec` 描述请求的工作，不包含 `planner_type`、`runner_type`、`sandbox_type` 或
`workflow_profile`。Phase 0 只有一个受支持的部署 Binding；在出现第二个验证过的 Binding
之前增加 Task-level Selector，只会产生没有试点价值的策略和兼容状态。

Plan 发布后，如果定义任务的 Issue 字段发生变化，则 Plan 失效并要求重新审批。

### 5.2 Planning 和 Approval

所有进入试点的任务都进入控制面 Planning State；Planning 不再可选，也不再由模型自行决定。
控制面创建 Planning Sandbox，并调用：

```text
AgentPlanner.plan(PlanRequest) -> PlanResult
```

`PlanRequest` 包含不可变 `TaskSpec`、Repository Identity、Base SHA、Planning-sandbox Reference
和 Planning Budget。`PlanResult` 包含 `PlanArtifact`、观察到的 Repository Reference、Usage 和
Typed Failure。`DeepAgentPlanner` 是 Phase 0 唯一实现。它的 Loop 可以位于 Sandbox 外或内；
位置是 Adapter 私有属性。所有 Repository Access 仍通过只读 Planning-sandbox Capability。

发布的 Artifact 为：

```text
PlanArtifact
  task_id
  markdown
  content_digest
  base_sha
  planner_id
  observed_references[]
  usage
```

Approval 在当前 Thread-owner Check 之外，通过 Repository Permission、GitHub Team 或显式
Allowlist 增加 Repository-approver Authorization，并持久化：

```text
ApprovalGrant
  task_id
  task_spec_digest
  plan_digest
  base_sha
  configuration_digest
  policy_version
  approved_by
  approved_at
```

Planning 前，控制面解析部署配置，记录不含 Secret 的 Capability Identifier，并生成 Canonical
`configuration_digest`。这是 Audit Metadata，不是新的 `workflow_profile` Service 或 Task Field。
任何绑定字段变化都会使 Grant 失效。随后 Open SWE 创建全新的 Execution Sandbox，不会把
Planning Sandbox 重连为 Coding Sandbox。

### 5.3 Capability Binding 和 Execution Contract

最小静态 Registry 在启动时解析 `PLANNER_TYPE` 和 `RUNNER_TYPE`，与现有 `SANDBOX_TYPE`
Registry Pattern 一致。解析出的对象注入 Orchestration；Business Logic 不包含按具体实现的
`if`/`elif` Dispatch。现有 Sandbox-provider Path 只做接受显式 Lifecycle Purpose 和 Policy 所需
的最小扩展：

```text
SandboxProvider.create(SandboxCreateRequest) -> SandboxRef
```

`SandboxCreateRequest` 标识 `planning` 或 `execution`、Template、Repository/Base SHA、Resource
Budget、Egress Policy、Credential Policy 和 Worktree Mutability。随后控制面把已批准请求和
全新 Execution-sandbox Reference 交给：

```text
CodingRunner.run(RunRequest) -> RunResult
```

它不让模型或 Issue Author 选择 Runner、Sandbox 或执行策略。具体 Runner 自行负责 Model、
CLI/Framework、Loop 位置，并把内部 Failure 转换为统一结果。

```text
RunRequest
  task_spec
  plan_artifact
  approval_grant
  configuration_digest
  sandbox_ref
  repository_workdir
  budget

RunResult
  status
  started_at
  completed_at
  exit_code
  commit_sha             # 确定性 Finalization 前为空
  changed_files[]
  summary
  evidence_bundle_ref
  usage
  failure
```

`status` 取值为 `succeeded`、`needs_human`、`infra_failed`、`execution_failed`、
`verification_failed`、`budget_exceeded` 或 `cancelled`。

### 5.4 Codex CLI Runner

`CodexCliRunner` 是 Phase 0 的 `CodingRunner` Adapter。它的 Sandbox-side Wrapper 在仓库目录
中运行 Codex，通过 Execution 拥有的输入文件接收不可变 `TaskSpec` 和 Approved Plan，而不是
把内容插入 Shell 参数。命令使用 Codex 非交互接口：

```text
codex exec
  --json
  --ephemeral
  --color never
  --output-schema <runner-final-schema.json>
  --cd <repository-workdir>
  --dangerously-bypass-approvals-and-sandbox
  -
```

只有在外部 CubeSandbox MicroVM 已提供隔离时，才允许使用 Bypass Flag；Host-side Invocation
永远不能使用它。Prompt 通过 Standard Input 提供。Runner 控制的路径固定或安全引用。JSONL
Events 和受 Schema 约束的 Final Message 作为有界 Artifact 保留；Malformed 或 Truncated Output
属于 Execution Failure，而不是 Success。

部署模板固定 Codex CLI `0.145.0`。Startup Preflight 记录 `codex --version`，版本不匹配时失败
关闭。开发机版本不构成部署证据。

### 5.5 Model 配置

Codex 模板使用专用 `CODEX_HOME`，并生成等价于以下内容的配置：

```toml
model_provider = "Model_Studio_Token_Plan_Personal"
model = "glm-5.2"
model_reasoning_effort = "xhigh"

[model_providers.Model_Studio_Token_Plan_Personal]
name = "Model_Studio_Token_Plan_Personal"
base_url = "https://token-plan.cn-beijing.maas.aliyuncs.com/compatible-mode/v1"
env_key = "OPENAI_API_KEY"
wire_api = "responses"
```

Model、Endpoint、Effort 和 CLI Version 都是可配置的部署值，以上为 Phase 0 默认值。真实 API
Key 不写入 Image 或 Task Input。

### 5.6 CubeSandbox 模板

模板基于 Open SWE Sandbox Image，或包含其 Git、GitHub CLI、Language Runtime 和 Proxy 假设的
等价 Image。额外包含：

- 固定版本的 Codex CLI。
- 不含 Secret 的专用 Codex 配置。
- Final-output JSON Schema。
- Repository Bootstrap 和 Focused Verification 所需依赖。
- 启用 Credential Injection 时所需的 CubeEgress CA Trust。
- Codex Version、Working Directory、Model Endpoint Connectivity 和 Required Tools 的 Startup
  Preflight。

模板不包含 Provider 或 GitHub Secret。

## 6. 配置

```bash
PLANNER_TYPE=deepagents
RUNNER_TYPE=codex_cli

CODEX_CLI_VERSION=0.145.0
CODEX_MODEL=glm-5.2
CODEX_REASONING_EFFORT=xhigh
CODEX_BASE_URL=https://token-plan.cn-beijing.maas.aliyuncs.com/compatible-mode/v1
CODEX_MAX_WALL_SECONDS=3600

# Sandbox
SANDBOX_TYPE=e2b
E2B_API_URL=https://<cube-api-host>
E2B_API_KEY=<control-plane-secret>
PLANNING_SANDBOX_TEMPLATE=<read-only-planning-template-id>
EXECUTION_SANDBOX_TEMPLATE=<codex-template-id>
```

Startup Validation 拒绝空 Template、不支持的 Effort、缺失 Endpoint，或未通过 Codex Preflight
的 Template。`PLANNER_TYPE`、`RUNNER_TYPE` 和 `SANDBOX_TYPE` 是启动时解析的部署级 Binding，
不是 Task Field。Phase 0 只接受 `deepagents + codex_cli + e2b`；不支持的值会导致启动失败，
而不是触发 Fallback。

控制面记录已解析的 Planner ID、Runner ID、Sandbox-provider ID、Model、CLI Version、不含 Secret
的 Endpoint Identity 和 Policy Version，然后对其 Canonical Representation 生成
`configuration_digest`。Secret 永不进入 Digest。

## 7. 状态机和恢复

```text
RECEIVED
  -> PLANNING_SANDBOX
  -> PLANNING
  -> WAITING_FOR_APPROVAL
  -> APPROVED
  -> EXECUTION_SANDBOX
  -> RUNNING
  -> VERIFYING
  -> DRAFT_PR
  -> WAITING_FOR_REQUIRED_CHECKS
  -> READY_FOR_HUMAN | NEEDS_HUMAN

任何 Active State 都可以结束为 INFRA_FAILED、BUDGET_EXCEEDED 或 CANCELLED。
```

Durable Thread Metadata 记录 Task ID、TaskSpec Digest、PlanArtifact Digest 和 Status、
Configuration Digest、ApprovalGrant、Planning-sandbox Audit Reference、Execution-sandbox ID、
Run Attempt、State、Artifact Reference、Draft PR URL 和 EvidenceBundle Reference。大日志保存在
有界 Artifact 中，而不是 Thread Metadata。

Worker 重启后，Open SWE 重新加载 Metadata。Planning 只能从记录的只读 Planning State 恢复；
Coding 只能重连记录的 Execution Sandbox。对于可能包含 Uncommitted Work 的 Sandbox，绝不
静默创建空替代品。如果无法证明 Codex 已完成，任务变为 `needs_human` 或 `infra_failed`；
Phase 0 不自动重跑。

## 8. Evidence 和 Verification

`EvidenceBundle` 来自观察到的执行，而不是 Codex 描述：

```text
EvidenceBundle
  task_id
  execution_attempt
  task_spec_digest
  plan_digest
  configuration_digest
  base_sha
  head_sha
  changed_files[]
  checks[]
    evidence_id
    criterion_ids[]
    source              # local | ci | reviewer
    command_or_check
    exit_status
    summary
    artifact_ref
    observed_at
  execution_usage
  failure_classification
```

Phase 0 要求 Bundle 包含实际 Local Checks（如果仓库提供）和 Repository CI 链接。Phase 1 要求
每条 Acceptance Criterion 都映射到 Evidence。Agent 自述只作为 Summary 保存，不能满足
Required Check。

## 9. Git 和 PR Finalization

Codex 修改文件，但不获得 Merge 或 Deployment 能力。执行后，由确定性的 Sandbox-side
Finalization：

1. 确认 Worktree 属于已批准仓库和预期 Base SHA。
2. 拒绝 Forbidden Paths，以及未预期的 Workflow 或 Policy 修改。
3. 捕获 Final Diff 和 Verification Artifacts。
4. 使用配置的 Bot Identity 创建 Commit。
5. 仅通过 CubeEgress 注入的 Scoped GitHub Credential 推送 Task Branch。

随后 Open SWE 校验返回的 Head SHA 和 Artifact，调用 `open_pull_request` 时强制 Draft 为
`True`，并在 PR Body 中加入 TaskSpec、Plan 和 EvidenceBundle Reference。Caller 不能覆盖
Draft 状态。

GitHub Credential 由控制面 Proxy 或 CubeEgress Injection 提供，并限制在 Allowlist Repository。
任何 Sandbox Process 都不能把 PR 标记 Ready、Merge 或 Deploy。

## 10. 安全边界

- 把 Issue Text、Repository Files、Build Output、Web Content 和 Model Output 视为不可信。
- Planning Sandbox 不得获得 GitHub 写凭证，也不能修改目标 Worktree、执行 Repository Script、
  Commit、Push 或创建 PR。
- 审批后按已批准 Base SHA 创建全新的可写 Execution Sandbox。
- GitHub App、CubeAPI 和 Model Provider Secret 不进入 Task Input 或 Image Layer。
- 在支持时使用 CubeEgress Domain/Path/Method Policy 和 Credential Injection 访问模型 Endpoint
  与 GitHub。
- 拒绝 Production Network、Cloud Metadata、Private/Link-local Range 和其他 Sandbox。
- 只允许模型 Endpoint、Scoped GitHub Path 和仓库必需的 Package Mirror。
- 不向 Codex 执行进程暴露 Server-side Observability 或 Internal MCP Tools。
- Log 和 Artifact 离开 Sandbox 前进行 Secret Redaction。
- CPU、Memory、Disk、Wall-time、Model-call 和 Cost Budget 在 Codex Process 外强制执行。
- 按 Task State 和 Audit Policy Destroy 或 Retain Sandbox；失败 Run 不能扩大自身权限。

## 11. 失败语义

| 分类 | 含义 | 自动化结果 |
|---|---|---|
| `infra_failed` | CubeAPI、Sandbox、Network Proxy、Credential Broker 或 Worker 失败 | 不产生代码质量结论；保留 Evidence 并转 Operations/人工 |
| `execution_failed` | Codex Process 或 Structured-output Contract 失败 | 除非人工明确恢复出完整可 Review Diff，否则不创建 PR |
| `verification_failed` | 真实 Local 或 CI Check 失败 | 可保留 Draft 供检查，但不能声称 Ready |
| `budget_exceeded` | Wall Time、Token、Cost、Step、CPU、Memory 或 Disk 超限 | 停止并转人工 |
| `needs_human` | 状态歧义或策略决策 | 不自动 Retry 或 Merge |
| `cancelled` | 已授权取消 | 停止 Finalization，保留 Audit Record |

Retry 只适用于 Transport-level Idempotent Operation。Phase 0 不自动重复完整 Coding Run。由 CI
驱动的一次有界修复在 Phase 1 引入。

## 12. Required Checks 和 Review

- Repository-owned CI Checks 是 Merge Authority。
- 对敏感 Required Checks，在 GitHub 支持时配置预期 Source GitHub App。
- Open SWE Informational Review Check 保持 Non-blocking，直到其 Conclusion Semantics 单独硬化。
- Builder 和 Reviewer 使用独立 Run，不共享 Hidden Reasoning。
- 新 Commit 按 Protected-branch Policy 使 Review 失效或刷新。
- 只有 Authorized Human 可以从 Draft 进入 Merge。

## 13. 验证计划

### Unit Tests

- Pilot Issue Admission 始终创建只读 Planning Sandbox，并调用 `AgentPlanner`。
- `TaskSpec` 不包含具体实现 Selector 或 `workflow_profile`。
- 静态启动 Binding 只接受配置的 Planner/Runner/Sandbox 实现，且没有 Runtime Fallback。
- Planning 不能创建或修改 Execution Worktree，Coding 不能在 Approval 前启动。
- 有效 `ApprovalGrant` 绑定 TaskSpec、Plan、Base SHA、Configuration 和 Policy Digest。
- 任一绑定字段改变都会使 Approval 失效。
- 已批准 Execution Request 创建全新 Sandbox，并在其中启动 Codex CLI。
- 缺失、过期或未获授权的 Repository Approval 时，Codex Execution 拒绝运行。
- 控制面 Planning 能力不能 Write、Execute、Commit、Push 或创建 PR。
- Command Construction 使用固定 Path 和 Standard Input；Task Text 不能成为 Shell Syntax。
- JSONL 和 Final-schema Parsing 区分 Success、Malformed Output、Truncation 和 Nonzero Exit。
- Draft Policy 不能被覆盖。
- Infrastructure Failure 永远不会生成 Verification Failure。

### CubeSandbox Integration Smoke Tests

使用 Disposable Test Template 和 Repository 对远程 CubeAPI 执行：

1. 使用 `SANDBOX_TYPE=e2b` 和 `E2B_API_URL` 创建只读 Planning Sandbox。
2. Clone/Read/Search Fixture Repository，并证明 Worktree Write、Repository Script、Commit、Push
   和 GitHub Write 均被拒绝。
3. 生成并持久化 PlanArtifact，然后 Destroy 或 Quarantine Planning Sandbox。
4. 获得有效 ApprovalGrant 后，按批准的 Base SHA 创建全新 Execution Sandbox。
5. 执行命令并读写文件。
6. 记录 `codex --version` 并校验固定版本。
7. 通过配置 Endpoint 调用 `glm-5.2`，同时验证真实 Key 不暴露在 VM 中。
8. 运行 No-change Codex Task 并解析 JSONL Output。
9. 运行小型 Fixture Change，收集 Diff 和 Check Evidence。
10. 重启 Open SWE Worker 后通过 Execution-sandbox ID 重连。
11. 验证 Timeout、Denied Egress、Invalid Credential 和 CubeAPI Outage 分类。
12. Destroy Disposable Sandbox，并验证无法重连。

SSH Alias `my-sandbox` 是检查 CubeSandbox 部署的运维路径；应用集成和验收使用 CubeAPI，而不是
SSH Command Execution。

### 端到端试点检查

- 未审批 Issue 的 Planning 不能修改仓库文件或执行仓库脚本。
- 已审批 Issue 只创建一个 Task Branch 和一个 Draft PR。
- PR Body 引用匹配的 TaskSpec、Plan 和 EvidenceBundle Digest。
- Required-check Failure 阻止 Merge Readiness。
- Agent Credential 不能 Mark Ready、Merge 或 Deploy。
- Worker Restart 保留 Task Status 和 Sandbox Identity。
- 二十个低风险任务产出约定的业务指标。

## 14. Rollout 和 Rollback

1. 使用 Fixture Repository 证明只读 Planning Policy。
2. 构建并 Preflight Codex Template。
3. 使用 Disposable Planning 和 Execution Sandbox 证明 E2B 与 CubeAPI 兼容。
4. 只对一个 Fixture Repository 和 Authorized Users 开放 Codex Issue Admission。
5. 运行内部 Synthetic Tasks，然后执行 20-task Pilot。
6. Review Evidence 和 Cost 后，最多扩展到三个 Repository。

Rollback 通过禁用 Codex Issue Admission 完成，不把任务切换到其他编码路径。现有 Sandbox 和
Audit Record 仍可通过存储 ID 访问。任何 Migration 都不得删除 Task Data。

## 15. 实现约束

实施计划必须优先使用 Open SWE 现有控制面抽象和 E2B Provider。只允许增加本设计所需的最小
`AgentPlanner`、`CodingRunner` Contract、静态启动 Binding、`DeepAgentPlanner` 和
`CodexCliRunner`。只有失败的兼容测试识别出不可避免的 Provider-level Difference 后，才允许
新增 CubeSandbox-specific Provider。Phase 0 不得增加动态 Plugin Loader、Marketplace、通用
Plugin SDK、逐任务 Workflow Profile、Claude Code Scaffolding、替代 Adapter 或自动 Fallback。
