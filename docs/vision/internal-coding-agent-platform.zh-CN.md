# 内部编码智能体平台

**状态：** 意图提案
**日期：** 2026-07-29
**读者：** 工程、平台、安全和仓库负责人
**规范说明：** 本文是英文原稿的简体中文对应版本；出现歧义时以英文原稿为准。

## 执行摘要

我们将把 Open SWE 改造成面向单团队、一至三个成熟仓库的生产最小版内部编码智能体。一个
GitHub issue 被转换为结构化任务，仓库授权 Approver 批准实施计划，隔离环境中的编码 Runner
产生变更，独立 CI 提供证据，最终由人工决定是否合并。

第一条生产 Binding 是：

```text
GitHub issue
  -> Open SWE 控制面
  -> 只读 Planning Sandbox
  -> AgentPlanner 生成 Plan
  -> 强制仓库审批
  -> 全新 Execution Sandbox
  -> CodingRunner 生成变更
  -> 确定性证据收集
  -> Draft PR
  -> GitHub required checks 和独立 Reviewer
  -> 人工合并
```

Open SWE 被收窄为可信控制面，并依赖三个可替换能力：`AgentPlanner`、`CodingRunner` 和现有
Sandbox Provider Contract。Phase 0 只验证一个部署 Binding：Deep Agents 负责 Planning，Codex
CLI 负责 Coding，现有 E2B Provider 指向 CubeSandbox。Claude Code、Daytona 等替代实现属于
未来工作，但控制面流程不依赖它们的内部实现。

## 问题

编码智能体已经能够生成有价值的仓库变更，但“模型能写代码”不等于“生产系统可用”。内部
部署还必须回答：

- 谁可以发起任务，可以操作哪些仓库？
- 到底请求并批准了什么？
- 不可信代码在哪里执行？
- 任务可以访问哪些凭证和网络？
- 什么证据证明每条验收标准都被检查？
- 基础设施故障、CI 失败或 Worker 重启后会发生什么？
- 谁可以合并或部署？

系统必须降低工程成本，同时不能把模型的自信转化为部署权限。

## 生产系统呈现的共同模式

本设计采用以下一手来源记录的趋同实践：

- [Open SWE](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents)
  组合维护中的 Harness、隔离云 Sandbox、精选工具、Middleware 和既有开发工作流。
- [OpenAI Codex 云环境](https://learn.chatgpt.com/docs/environments/cloud-environment)
  在逐任务容器中操作仓库，区分 Setup 与 Agent 阶段，在 Agent 执行前移除 Setup Secret，并
  默认关闭 Agent 的互联网访问。
- [Claude Code 安全说明](https://code.claude.com/docs/en/security)采用权限边界、文件系统与网络
  隔离、默认拒绝的命令匹配和凭证代理。
- [Stripe Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
  把隔离 Devbox、Agent Loop 与确定性的 Git、Lint、Test 和有界 CI 阶段组合起来；生成的 PR
  仍由人工 Review。
- [GitHub Protected Branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
  提供独立执行的 Status Checks、Required Reviews、旧审批失效和 Check 来源约束。
- [Kubernetes RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/)把可选的
  Workload-level Name 映射到管理员控制的 Runtime Handler；未指定时使用默认 Runtime。
- [GitHub Actions Self-hosted Runner Routing](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/use-in-a-workflow)
  通过 Label 或 Group 路由 Job，而
  [Runner-group Access Policy](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access)
  限制哪些 Repository 可以使用该 Group。
- [Temporal Task Queues](https://docs.temporal.io/task-queue)把命名任务路由到兼容 Worker 能力，
  Caller 不需要知道 Worker 的具体实现。

这些来源对于 Agent Loop 本身在 Sandbox 内还是外存在不同实现，但它们认同更重要的边界：
隔离不可信仓库执行、代理凭证，并把合并权限留在 Agent 之外。

这些路由系统只在存在多个管理员批准的目标时增加 Workload-level Name。因此 Phase 0 把能力
选择留在部署配置中，并记录已解析 Configuration Digest，不增加只有一个取值的 Task Profile。

## 产品原则

### 1. 受控自治

Agent 只能在明确授权的任务边界内自治。它可以准备 Draft PR，但不能 Merge 或 Deploy。

### 2. 控制面和执行面分离

Open SWE 负责身份、仓库策略、任务状态、审批、预算、审计、失败分类和 PR 门禁。CubeSandbox
负责一次性仓库工作区，以及所有受仓库内容影响的命令。

### 3. 稳定能力，单一 Phase 0 Binding

控制面调用稳定的 Planning、Coding 和 Sandbox 能力。部署级配置在启动时解析这些能力一次；
Task Orchestration 不包含具体实现分支。Phase 0 只支持一个验证过的 Binding，并且没有备用编码
路径。它不新增逐任务 `workflow_profile`、动态插件发现或未使用的替代 Adapter。

### 4. 证据高于 Agent 自述

Agent 说“测试通过”不构成证据。平台记录真实命令、退出状态、相关输出、Commit 身份和 GitHub
required-check 结果，并把验收标准映射到证据项。

### 5. 安全默认失败关闭

仓库必须进入 Allowlist。试点任务强制 Plan 审批。网络默认拒绝或使用 Allowlist。存在代理注入
能力时，长期凭证不得进入 Sandbox。无法识别的 Runner 输出、缺失证据和基础设施歧义都会
停止自动化，而不是被解释为代码成功。

### 6. 把 Open SWE 收窄到控制面职责

目标路径使用 Open SWE 执行策略与编排，而不绑定某个具体 Planner 或 Coding Loop。具体 Adapter
自行负责 Model、Framework、CLI 和 Loop 位置；Open SWE 只负责能力 Contract、部署 Binding、
策略输入、结构化输出和生命周期。

```text
AgentPlanner.plan(PlanRequest) -> PlanResult
CodingRunner.run(RunRequest) -> RunResult
SandboxProvider.create(SandboxCreateRequest) -> SandboxRef
```

## 目标架构

```text
GitHub Issue
    ↓
Open SWE 控制面
    ├─ Repo allowlist
    ├─ TaskSpec
    ├─ Budget / timeout
    └─ 创建只读 Planning Sandbox
              ↓
        AgentPlanner
        └─ Phase 0: DeepAgentPlanner
              ↓
        PlanArtifact
              ↓
Repository Approver 批准精确 Plan + configuration digest
              ↓
Open SWE 创建全新的可写 Execution Sandbox
              ↓
        CodingRunner
        └─ Phase 0: CubeSandbox 内的 CodexCliRunner
             ├─ glm-5.2，经 CubeEgress 访问
             ├─ Repo / Shell / Tests
             └─ Commit / Push
              ↓
Open SWE 校验 RunResult + EvidenceBundle
    ↓
Draft PR
    ↓
GitHub Required Checks
    ↓
独立 Reviewer
    ↓
人工 Merge
```

由于 CubeSandbox 暴露 E2B 兼容 API，Open SWE 现有 E2B 集成是首选候选方案。这是由源码支持的
兼容性假设，不是运行时结论；远程 Smoke Test 必须证明 Create、Reconnect、命令执行、Timeout
和 Destroy 行为。

## Phase 0：两周内证明价值

### 范围

- 单组织、单团队。
- 一至三个具有可靠测试的成熟仓库。
- GitHub issue 是可度量试点的唯一任务入口。
- 结构化 Issue Template 生成 `TaskSpec`。
- 编码前必须由仓库授权 Approver 批准已发布 Plan。
- Planning 使用只读 Sandbox；审批后的 Coding 使用全新的可写 Sandbox。
- Phase 0 绑定 `DeepAgentPlanner`、`CodexCliRunner` 和指向 CubeSandbox 的现有 E2B Provider。
- PR 始终为 Draft。
- 现有 GitHub required checks 和独立 Reviewer 决定是否具备合并资格。
- 所有合并均由人工完成。

### 验收

- 执行 20 个真实、低风险工程任务。
- Worker 重启不会丢失任务状态或恢复所需的 Sandbox 身份。
- 每个生成的 PR 都关联 `TaskSpec`、Approved Plan 和 `EvidenceBundle`。
- 基础设施故障永远不会变成“代码错误”结论。
- 任何 Agent 身份都不能 Merge 或 Deploy。
- 测量接受率、人工返工时间、错误逃逸、端到端耗时和单任务成本。

### 非目标

- 多租户平台隔离和计费。
- 自动 Merge 或 Deploy。
- 任意仓库或不可信公开贡献者。
- Runner Marketplace 或通用插件 SDK。
- 逐任务 Workflow Profile 或任意 Planner/Runner/Sandbox 组合。
- Phase 0 实现 Claude Code。
- 用 Agent 生成的验证替代仓库 CI。

## Phase 1：强化验证

- 每条验收标准映射到一条或多条证据记录。
- CI 失败后允许一次有界修复，之后转人工。
- Builder 与 Reviewer 保持独立，不共享隐藏推理。
- 增加失败分类、审计留存、预算、仓库 Allowlist 和运维看板。

## 用户旅程

1. 获授权工程师使用批准的模板创建 Issue。
2. Open SWE 校验仓库并实体化 `TaskSpec`。
3. Open SWE 创建只读 Planning Sandbox，并调用配置的 `AgentPlanner`。
4. Planner 发布 `PlanArtifact`；Planning Sandbox 不能修改目标 Worktree、执行仓库脚本或接收
   GitHub 写凭证。
5. 仓库授权 Approver 批准精确的 TaskSpec、Plan、Base SHA、Execution Configuration Digest 和
   Policy Version。
6. Open SWE 创建全新的可写 Execution Sandbox，并调用配置的 `CodingRunner`。
7. Codex CLI 只在该 Phase 0 Sandbox 内工作；Sandbox-side 逻辑运行 Checks，并使用 CubeEgress 注入的
   Scoped Credential Commit 和 Push Task Branch。
8. Open SWE 收集并校验 `RunResult`、Diff、Evidence、Usage 和 Failure Status。
9. 符合资格的工作由 Open SWE 创建为 Draft PR。
10. GitHub required checks 和独立 Reviewer 检查真实 Commit。
11. 人工要求返工、关闭 PR 或合并。

## 成功的含义

当工程师愿意把常规低风险任务交给系统，因为系统边界可预测、失败诚实，而且 Review 证据的
成本低于人工完成变更时，项目才算成功。Agent 动作数量、生成代码行数或自述完成数都不是成功
指标。

## 决策摘要

- 使用 Open SWE 作为可信控制面。
- 如果运行时兼容测试通过，复用其 E2B Sandbox Provider 对接 CubeSandbox。
- 依赖可替换的 `AgentPlanner`、`CodingRunner` 和 Sandbox Provider 能力，同时 Phase 0 只支持
  一个部署 Binding。
- 使用 Deep Agents Planning，并使用 CubeSandbox 内的 Codex CLI Coding。
- Planner、Runner、Sandbox、Model 和 Endpoint 都是部署配置；在出现第二个受支持 Binding
  之前，不增加逐任务 `workflow_profile`。
- 强制 Plan 审批、Draft PR、独立 Required Checks 和人工合并。
- Claude Code 和其他 Runner 仅作为未来可能性；在第一条路径证明前，推迟它们和多租户。
