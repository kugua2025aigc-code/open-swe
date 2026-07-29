# Internal Coding Agent Platform

**Status:** Proposed intent
**Date:** 2026-07-29
**Audience:** Engineering, platform, security, and repository owners
**Normative language:** This English document is the source for its Simplified Chinese translation.

## Executive summary

We will adapt Open SWE into a production-minimal internal coding agent for one team and one to
three mature repositories. A GitHub issue becomes a structured task, a repository-authorized
approver approves the implementation plan, an isolated coding runner produces a change, independent
CI supplies the evidence, and a human decides whether to merge.

The first production binding is:

```text
GitHub issue
  -> Open SWE control plane
  -> read-only planning sandbox
  -> AgentPlanner produces a plan
  -> mandatory repository approval
  -> fresh execution sandbox
  -> CodingRunner produces a change
  -> deterministic evidence collection
  -> draft pull request
  -> GitHub required checks and independent review
  -> human merge
```

Open SWE is narrowed to the trusted control plane and depends on three replaceable capabilities:
`AgentPlanner`, `CodingRunner`, and the existing sandbox-provider contract. Phase 0 validates one
deployment binding: Deep Agents planning, Codex CLI coding, and the existing E2B provider pointed at
CubeSandbox. Alternative implementations such as Claude Code or Daytona remain future work, but
the control-plane workflow does not depend on their internals.

## The problem

Coding agents are already capable of making useful repository changes, but a useful model is not a
production system. An internal deployment also needs to answer:

- Who may start work, and against which repositories?
- What exactly was requested and approved?
- Where can untrusted code execute?
- Which credentials and networks can the task reach?
- What evidence demonstrates that each acceptance criterion was checked?
- What happens after an infrastructure failure, a CI failure, or a worker restart?
- Who is allowed to merge or deploy?

The system must reduce engineering effort without converting model confidence into deployment
authority.

## Patterns from production systems

The design follows convergent practices documented by first-party sources:

- [Open SWE](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents)
  combines a maintained harness, isolated cloud sandboxes, curated tools, middleware, and existing
  developer workflows.
- [OpenAI Codex cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environment)
  place repository work in per-task containers, separate setup from the agent phase, remove setup
  secrets before agent execution, and disable agent internet access by default.
- [Claude Code security](https://code.claude.com/docs/en/security) uses permission boundaries,
  filesystem and network isolation, fail-closed command matching, and credential proxies.
- [Stripe Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
  combine isolated devboxes and agent loops with deterministic git, lint, test, and bounded CI
  stages; generated pull requests still receive human review.
- [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
  provide independently enforced status checks, required reviews, stale-approval dismissal, and
  source-bound checks.
- [Kubernetes RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/) maps an
  optional workload-level name to an administrator-controlled runtime handler and otherwise uses
  the default runtime.
- [GitHub Actions self-hosted runner routing](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/use-in-a-workflow)
  routes jobs by labels or groups, while
  [runner-group access policy](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access)
  limits which repositories may use a group.
- [Temporal Task Queues](https://docs.temporal.io/task-queue) route named work to compatible Worker
  capabilities without exposing Worker implementation details to the caller.

These sources differ on whether the agent loop itself runs inside or outside the sandbox. They agree
on the more important boundary: untrusted repository execution is isolated, credentials are
mediated, and merge authority stays outside the agent.

The routing systems add a workload-level name only when multiple administrator-approved targets
exist. Phase 0 therefore keeps capability selection in deployment configuration and records the
resolved configuration digest; it does not add a one-value task profile.

## Product principles

### 1. Controlled autonomy

The agent may operate autonomously only inside an explicitly granted task boundary. It may prepare
a draft pull request; it may not merge or deploy.

### 2. Control plane and execution plane are separate

Open SWE owns identity, repository policy, task state, approval, budget, audit, failure
classification, and pull-request gates. CubeSandbox owns the disposable repository workspace and
all commands influenced by repository content.

### 3. Stable capabilities, one Phase 0 binding

The control plane invokes stable planning, coding, and sandbox capabilities. Deployment-level
configuration resolves those capabilities once at startup; task orchestration contains no
implementation-specific branching. Phase 0 supports exactly one validated binding and no fallback
coding path. It does not add a per-task `workflow_profile`, dynamic plugin discovery, or unused
alternative adapters.

### 4. Evidence beats agent claims

An agent saying “tests pass” is not evidence. The platform records actual commands, exit status,
relevant output, commit identity, and GitHub required-check results. Acceptance criteria map to
evidence items.

### 5. Security defaults fail closed

Repositories are allowlisted. Plan approval is mandatory for the pilot. Network access is denied or
allowlisted. Long-lived credentials do not enter the sandbox when a proxy can inject them. Unknown
runner output, missing evidence, and infrastructure ambiguity stop automation rather than being
interpreted as successful code.

### 6. Narrow Open SWE to control-plane responsibilities

The target path uses Open SWE for policy and orchestration, not for a particular planner or coding
loop. Concrete adapters own their model, framework, CLI, and loop placement. Open SWE owns only the
capability contracts, deployment binding, policy inputs, structured outputs, and lifecycle.

```text
AgentPlanner.plan(PlanRequest) -> PlanResult
CodingRunner.run(RunRequest) -> RunResult
SandboxProvider.create(SandboxCreateRequest) -> SandboxRef
```

## Target architecture

```text
GitHub Issue
    ↓
Open SWE Control Plane
    ├─ Repo allowlist
    ├─ TaskSpec
    ├─ Budget / timeout
    └─ Create read-only Planning Sandbox
              ↓
        AgentPlanner
        └─ Phase 0: DeepAgentPlanner
              ↓
        PlanArtifact
              ↓
Repository Approver approves exact Plan + configuration digest
              ↓
Open SWE creates fresh mutable Execution Sandbox
              ↓
        CodingRunner
        └─ Phase 0: CodexCliRunner in CubeSandbox
             ├─ glm-5.2 through CubeEgress
             ├─ Repo / Shell / Tests
             └─ Commit / Push
              ↓
Open SWE validates RunResult + EvidenceBundle
    ↓
Draft PR
    ↓
GitHub Required Checks
    ↓
Independent Reviewer
    ↓
Human Merge
```

Open SWE's existing E2B integration is the first integration candidate because CubeSandbox exposes
an E2B-compatible API. This is a source-supported compatibility hypothesis, not a runtime claim; a
remote smoke test must prove create, reconnect, command execution, timeout, and destroy behavior.

## Phase 0: prove value in two weeks

### Scope

- One organization and one team.
- One to three mature repositories with reliable tests.
- GitHub issues are the only task trigger for the measured pilot.
- A structured issue template produces a `TaskSpec`.
- A repository-authorized approver must approve a published plan before coding begins.
- Planning uses a read-only sandbox; approved coding uses a fresh mutable sandbox.
- Phase 0 binds `DeepAgentPlanner`, `CodexCliRunner`, and the existing E2B provider pointed at
  CubeSandbox.
- Pull requests are always drafts.
- Existing GitHub required checks and an independent reviewer gate merge eligibility.
- A human performs every merge.

### Acceptance

- Run 20 real, low-risk engineering tasks.
- Worker restarts do not lose task status or the sandbox identity needed for recovery.
- Every produced pull request links a `TaskSpec`, approved plan, and `EvidenceBundle`.
- Infrastructure failures never become “the code is wrong” conclusions.
- No agent identity can merge or deploy.
- Measure acceptance rate, human rework time, escaped defects, wall-clock latency, and cost per task.

### Non-goals

- Multi-tenant platform isolation and billing.
- Automatic merge or deployment.
- Arbitrary repositories or untrusted public contributors.
- A runner marketplace or generic plugin SDK.
- Per-task workflow profiles or arbitrary Planner/Runner/Sandbox combinations.
- Claude Code implementation in Phase 0.
- Replacing repository CI with agent-generated validation.

## Phase 1: harden verification

- Map every acceptance criterion to one or more evidence records.
- Allow one bounded repair attempt after CI failure, then route to a human.
- Keep builder and reviewer independent; they do not share hidden reasoning.
- Add failure taxonomy, audit retention, budgets, repository allowlists, and operational dashboards.

## User journey

1. An authorized engineer opens an issue using the approved template.
2. Open SWE validates the repository and materializes a `TaskSpec`.
3. Open SWE creates a read-only planning sandbox and invokes the configured `AgentPlanner`.
4. The planner publishes a `PlanArtifact`; the planning sandbox cannot modify the target worktree,
   execute repository scripts, or receive GitHub write credentials.
5. A repository-authorized approver approves the exact TaskSpec, plan, base SHA, execution
   configuration digest, and policy version.
6. Open SWE creates a fresh mutable execution sandbox and invokes the configured `CodingRunner`.
7. Codex CLI works only inside that Phase 0 sandbox; sandbox-side logic runs checks, commits, and
   pushes the task branch with scoped credentials injected by CubeEgress.
8. Open SWE collects and validates the `RunResult`, diff, evidence, usage, and failure status.
9. Eligible work becomes a draft pull request created by Open SWE.
10. GitHub required checks and an independent reviewer evaluate the actual commit.
11. A human requests rework, closes the pull request, or merges it.

## Success means

The project succeeds when engineers trust it with routine low-risk tasks because its boundaries are
predictable, its failures are honest, and its evidence is cheaper to review than writing the change
manually. Success is not the number of agent actions, generated lines, or self-reported completions.

## Decision summary

- Use Open SWE as the trusted control plane.
- Reuse its E2B sandbox provider for CubeSandbox if runtime compatibility passes.
- Depend on replaceable `AgentPlanner`, `CodingRunner`, and sandbox-provider capabilities while
  supporting only one deployment binding in Phase 0.
- Use Deep Agents for planning and Codex CLI inside CubeSandbox for coding.
- Keep Planner, Runner, Sandbox, model, and endpoint as deployment configuration; do not add a
  per-task `workflow_profile` until more than one supported binding exists.
- Require plan approval, draft pull requests, independent required checks, and human merge.
- Treat Claude Code and other runners as future possibilities only; defer them and multi-tenancy
  until the first path is proven.
