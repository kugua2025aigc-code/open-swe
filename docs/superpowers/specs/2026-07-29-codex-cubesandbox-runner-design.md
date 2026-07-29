# Codex CLI Runner on CubeSandbox: Phase 0 Design

**Status:** Proposed for user review
**Date:** 2026-07-29
**Parent intent:** [Internal Coding Agent Platform](../../vision/internal-coding-agent-platform.md)
**Target branch:** `feat/codex-cubesandbox`
**Source baseline:** `f2dc7cd`
**Normative language:** This English document is the source for its Simplified Chinese translation.

## 1. Objective

Add a production-minimal, GitHub-issue-driven path in which Open SWE remains the trusted control
plane, invokes a replaceable `AgentPlanner`, and invokes a replaceable `CodingRunner` only after a
repository-authorized approver approves the exact plan and resolved configuration. The result is
always a draft pull request and remains subject to repository-owned required checks and human merge.

Phase 0 validates one deployment binding: `DeepAgentPlanner`, `CodexCliRunner`, and the existing E2B
provider pointed at CubeSandbox. The contracts remain replaceable without adding a per-task
`workflow_profile`, dynamic plugin system, or unused alternative adapters. A CubeSandbox-specific
provider is avoided if the existing E2B provider passes compatibility tests against CubeAPI.

## 2. Phase 0 scope

- One organization, one team, and one to three allowlisted repositories.
- GitHub issues are the only measured trigger.
- Only issues matching the repository's structured template are admitted.
- Only low-risk tasks enter the automated runner path.
- Plan approval is mandatory before repository writes.
- Planning runs against a read-only planning sandbox; coding receives a fresh mutable execution
  sandbox only after approval.
- `DeepAgentPlanner` is the only Phase 0 `AgentPlanner` implementation.
- `CodexCliRunner` inside CubeSandbox is the only Phase 0 `CodingRunner` implementation.
- Codex CLI version `0.145.0` is pinned in the deployment template.
- The default model is `glm-5.2` through the configured Alibaba Cloud OpenAI-compatible endpoint.
- Reasoning effort defaults to `xhigh`.
- Pull requests are draft-only; agents cannot merge or deploy.

### Non-goals

- Claude Code implementation.
- A generic runner plugin marketplace.
- Dynamic plugin discovery or a generic plugin SDK.
- Per-task workflow profiles or arbitrary Planner/Runner/Sandbox combinations.
- Multi-tenant isolation, quotas, and billing.
- Automatic merge or deployment.
- Replacing GitHub Actions or repository CI.
- CI auto-repair in Phase 0; one bounded repair belongs to Phase 1.
- Reworking the reviewer or analyzer graphs except where required to consume evidence.

## 3. Source-confirmed baseline

The design starts from these current repository facts:

| Capability | Current support | Source-confirmed gap or reuse action |
|---|---|---|
| GitHub issue ingress | Reusable | Webhook verification and issue routing already exist. Admission still needs `TaskSpec`, template-version, and risk validation. |
| Repository allowlist | Partial | [`_is_repo_allowed`](../../../agent/webhooks/common.py#L565) is fail-open when both allowlists are empty; the pilot must fail closed. |
| Planning UI and store | Partial | Plan storage, comments, and approval exist, but plan mode is optional and model-selected in [`agent/server.py`](../../../agent/server.py#L978). |
| Read-only planning | Insufficient | Plan mode leaves `execute` available and relies on prompt discipline for non-mutation in [`agent/server.py`](../../../agent/server.py#L528). A policy-enforced planning sandbox is required. |
| Approval identity | Insufficient | [`approve_plan`](../../../agent/tools/approve_plan.py#L34) checks thread ownership, not repository-approver authorization, and does not bind a plan digest. |
| Sandbox provider | Reusable | [`agent/utils/sandbox.py`](../../../agent/utils/sandbox.py#L12) already has a static provider registry selected by `SANDBOX_TYPE`. |
| E2B integration | Compatibility candidate | [`agent/integrations/e2b.py`](../../../agent/integrations/e2b.py#L11) supports create, template selection, and reconnect; remote CubeAPI smoke tests must prove compatibility. |
| Sandbox recovery | Reusable | Sandbox identity is persisted per thread and can be reconnected after process restart. |
| Planner abstraction | Missing | The main path is assembled directly with `create_deep_agent`; there is no `AgentPlanner` contract or registry. |
| Coding runner abstraction | Missing | The main path is assembled directly with `create_deep_agent` in [`agent/server.py`](../../../agent/server.py#L1020); there is no `CodingRunner` contract or Codex CLI path. |
| Draft pull requests | Partial | [`open_pull_request`](../../../agent/tools/open_pull_request.py#L748) defaults to draft but accepts `draft=False`; the pilot must remove that choice. |
| Independent reviewer | Partial | A separate reviewer graph is registered in [`langgraph.json`](../../../langgraph.json#L5), but its published check is informational and always successful in [`agent/utils/github_checks.py`](../../../agent/utils/github_checks.py#L156). |
| Budget and evidence | Partial or missing | Model-call and timeout controls exist, but per-task cost limits, `RunResult`, `EvidenceBundle`, and the target failure taxonomy do not. |

CubeSandbox's official examples configure its E2B-compatible endpoint through `E2B_API_URL`, an API
key, and a template ID. Source compatibility makes provider reuse the smallest design, but only the
integration smoke suite may promote that assumption to a supported configuration.

## 4. Architecture decisions

### D1. Preserve Open SWE as the control plane

Open SWE continues to own webhook authentication, repository allowlists, task and plan state,
sandbox lifecycle, budgets, failure classification, audit records, evidence collection, and
pull-request policy. It does not run the Phase 0 coding loop.

### D2. Separate three replaceable capabilities

The control plane depends on `AgentPlanner`, `CodingRunner`, and the existing sandbox-provider
contract. Static startup configuration resolves each implementation once; orchestration code does
not branch on implementation names. Phase 0 exposes exactly one supported binding:

```text
AgentPlanner    -> DeepAgentPlanner
CodingRunner    -> CodexCliRunner
SandboxProvider -> existing E2B provider -> CubeSandbox
```

There is no automatic fallback to the current in-process coding path. Claude Code, alternate
planners, and Daytona are future implementations, not Phase 0 scaffolding.

### D3. Separate planning and execution sandboxes

Planning needs repository context, so the control plane creates a read-only planning sandbox before
approval. It may clone, fetch, and search the repository, and it may write plan/log artifacts outside
the target worktree. It cannot modify the worktree, execute untrusted repository scripts, receive
GitHub write credentials, commit, push, or open a pull request.

After valid approval, the planning sandbox is no longer used for coding. The control plane creates a
fresh mutable execution sandbox at the approved base SHA. This prevents planning-time state from
silently becoming approved repository changes.

### D4. Reuse the existing E2B provider first

The intended CubeSandbox configuration is:

```bash
SANDBOX_TYPE=e2b
E2B_API_URL=https://<cube-api-host>
E2B_API_KEY=<control-plane-secret>
PLANNING_SANDBOX_TEMPLATE=<read-only-planning-template-id>
EXECUTION_SANDBOX_TEMPLATE=<codex-template-id>
```

A new `cubesandbox` provider is added only if a specific, documented incompatibility cannot be
fixed in the existing E2B integration without changing behavior for E2B Cloud.

### D5. Make planning and approval control-plane capabilities

Open SWE invokes the configured `AgentPlanner` under the read-only policy and publishes its
`PlanArtifact`. Approval remains a control-plane responsibility, not a planner capability. No coding
process starts until a repository-authorized approver approves the exact TaskSpec, plan, base SHA,
resolved configuration, and policy version; approval, not model judgment, advances the task.

### D6. Deterministic systems own irreversible and evidentiary steps

Codex modifies the sandbox workspace. A sandbox-side wrapper runs checks, commits, and pushes the
task branch with scoped credentials injected by CubeEgress. Open SWE then validates and collects the
`RunResult` and `EvidenceBundle`, opens a draft pull request, and records immutable references.
GitHub required checks, the independent reviewer, and humans retain merge authority.

## 5. Component model

```mermaid
flowchart TD
    Issue["Structured GitHub issue"] --> Admission["Admission and TaskSpec"]
    Admission --> PlanningSandbox["Read-only planning sandbox"]
    PlanningSandbox --> Planner["AgentPlanner: DeepAgentPlanner"]
    Planner --> Approval["PlanArtifact and repository approval"]
    Approval --> Budget["Approval digest, budget, and timeout gate"]
    Budget --> E2B["Create fresh execution sandbox through E2B provider"]
    E2B --> Cube["CubeSandbox MicroVM"]
    Cube --> Codex["CodingRunner: CodexCliRunner with glm-5.2"]
    Codex --> Workspace["Repository, shell, tests, commit, push"]
    Workspace --> Evidence["Open SWE collects RunResult and EvidenceBundle"]
    Evidence --> Draft["Draft pull request"]
    Draft --> Checks["GitHub required checks"]
    Checks --> Reviewer["Independent reviewer"]
    Reviewer --> Human["Human merge decision"]
```

### 5.1 Admission and `TaskSpec`

Admission validates the webhook, actor, organization, repository allowlist, issue template version,
and low-risk classification. It materializes an immutable task record:

```text
TaskSpec
  task_id
  repository              # owner/name
  issue_number
  issue_url
  requested_by
  title
  problem_statement
  acceptance_criteria[]   # stable criterion IDs and text
  constraints[]
  risk_level              # Phase 0 accepts only low
  created_at
  source_digest
```

`TaskSpec` describes the requested work. It does not contain `planner_type`, `runner_type`,
`sandbox_type`, or `workflow_profile`. Phase 0 has only one supported deployment binding; adding a
task-level selector before a second validated binding exists would create policy and compatibility
states with no pilot value.

Changing task-defining issue fields after plan publication invalidates the plan and requires a new
approval.

### 5.2 Planning and approval

All admitted pilot tasks enter a control-plane planning state; planning is no longer optional or
left to model judgment. The control plane creates the planning sandbox and calls:

```text
AgentPlanner.plan(PlanRequest) -> PlanResult
```

`PlanRequest` contains the immutable `TaskSpec`, repository identity, base SHA, planning-sandbox
reference, and planning budget. `PlanResult` contains a `PlanArtifact`, observed repository
references, usage, and a typed failure. `DeepAgentPlanner` is the only Phase 0 implementation. Its
loop may run outside or inside the sandbox; that placement is adapter-private. All repository access
still goes through the read-only planning-sandbox capability.

The published artifact is:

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

Approval extends the current thread-owner check with repository-approver authorization through
repository permission, a GitHub Team, or an explicit allowlist. It persists:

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

Before planning, the control plane resolves deployment configuration and records non-secret
capability identifiers plus a canonical `configuration_digest`. This is audit metadata, not a new
`workflow_profile` service or task field. Any bound-field change invalidates the grant. Open SWE then
creates a fresh execution sandbox; it does not reconnect the planning sandbox for coding.

### 5.3 Capability binding and execution contract

Minimal static registries resolve `PLANNER_TYPE` and `RUNNER_TYPE` at startup, matching the existing
`SANDBOX_TYPE` registry pattern. The resolved objects are injected into orchestration; business logic
does not contain implementation-specific `if`/`elif` dispatch. The existing sandbox-provider path
is extended only enough to accept an explicit lifecycle purpose and policy:

```text
SandboxProvider.create(SandboxCreateRequest) -> SandboxRef
```

`SandboxCreateRequest` identifies `planning` or `execution`, the template, repository/base SHA,
resource budget, egress policy, credential policy, and worktree mutability. The control plane then
hands the approved request and fresh execution-sandbox reference to:

```text
CodingRunner.run(RunRequest) -> RunResult
```

It does not ask a model or Issue author to select the runner, sandbox, or execution policy. A
concrete runner owns its model, CLI/framework, loop placement, and translation of internal failures
into the common result.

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
  commit_sha             # absent until deterministic finalization
  changed_files[]
  summary
  evidence_bundle_ref
  usage
  failure
```

`status` is one of `succeeded`, `needs_human`, `infra_failed`, `execution_failed`, `verification_failed`,
`budget_exceeded`, or `cancelled`.

### 5.4 Codex CLI runner

`CodexCliRunner` is the Phase 0 `CodingRunner` adapter. Its sandbox-side wrapper runs Codex in the
repository directory. It receives the immutable `TaskSpec` and approved plan through an
execution-owned input file, not interpolated shell arguments. The command uses Codex's
non-interactive interface:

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

The bypass flag is permitted only inside the externally isolated CubeSandbox MicroVM. It is never
used for a host-side invocation. Prompt content is supplied on standard input. Runner-controlled
paths are fixed or safely quoted. JSONL events and the schema-constrained final message are retained
as bounded artifacts; malformed or truncated output is an execution failure, not success.

The deployment template pins Codex CLI `0.145.0`. Startup preflight records `codex --version` and
fails closed on a mismatch. A developer-host version is not deployment evidence.

### 5.5 Model configuration

The Codex template uses a dedicated `CODEX_HOME` and generated configuration equivalent to:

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

Model, endpoint, effort, and CLI version are configurable deployment values, with the values above
as the Phase 0 defaults. The real API key is not baked into the image or task input.

### 5.6 CubeSandbox template

The template is built from the Open SWE sandbox image or an equivalent image containing its required
git, GitHub CLI, language runtime, and proxy assumptions. It additionally contains:

- Codex CLI at the pinned version.
- Dedicated non-secret Codex configuration.
- The final-output JSON schema.
- Repository bootstrap and focused verification prerequisites.
- CubeEgress CA trust when credential injection is enabled.
- A startup preflight for Codex version, working directory, model endpoint reachability, and required
  tools.

The template contains no provider or GitHub secrets.

## 6. Configuration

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

Startup validation rejects an empty template, unsupported effort, missing endpoint, or a template
that fails the Codex preflight. `PLANNER_TYPE`, `RUNNER_TYPE`, and `SANDBOX_TYPE` are deployment-level
bindings resolved at startup. They are not task fields. Phase 0 accepts only
`deepagents + codex_cli + e2b`; unsupported values fail startup rather than falling back.

The control plane records the resolved planner ID, runner ID, sandbox-provider ID, model, CLI
version, non-secret endpoint identity, and policy version, then hashes their canonical
representation into `configuration_digest`. Secrets are never included.

## 7. State machine and recovery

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

Any active state may end as INFRA_FAILED, BUDGET_EXCEEDED, or CANCELLED.
```

Durable thread metadata records task ID, TaskSpec digest, PlanArtifact digest and status,
configuration digest, ApprovalGrant, planning-sandbox audit reference, execution-sandbox ID, run
attempt, state, artifact references, draft PR URL, and EvidenceBundle reference. Large logs remain in
bounded artifacts rather than thread metadata.

After a worker restart, Open SWE reloads metadata. Planning may resume only against the recorded
read-only planning state. Coding reconnects only to the recorded execution sandbox. Open SWE never
silently creates an empty replacement for a sandbox that may contain uncommitted work. If Codex
completion cannot be proven, the task becomes `needs_human` or `infra_failed`; it is not rerun
automatically in Phase 0.

## 8. Evidence and verification

An `EvidenceBundle` is produced from observed execution, not Codex's prose:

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

Phase 0 requires the bundle to contain actual local checks when available and links to repository
CI. Phase 1 requires every acceptance criterion to map to evidence. Agent self-description is stored
only as a summary and cannot satisfy a required check.

## 9. Git and pull-request finalization

Codex changes files but does not receive merge or deployment capabilities. After execution,
deterministic sandbox-side finalization:

1. Confirms the worktree belongs to the approved repository and expected base SHA.
2. Rejects forbidden paths and unexpected workflow or policy changes.
3. Captures the final diff and verification artifacts.
4. Creates a commit with the configured bot identity.
5. Pushes only the task branch through scoped GitHub credentials injected by CubeEgress.

Open SWE then verifies the returned head SHA and artifacts, calls `open_pull_request` with draft
forced to `True`, and adds TaskSpec, plan, and EvidenceBundle references to the PR body. Callers
cannot override draft status.

The GitHub credential is supplied by a control-plane proxy or CubeEgress injection and is scoped to
the allowlisted repository. No sandbox process can mark the PR ready, merge it, or deploy it.

## 10. Security boundaries

- Treat issue text, repository files, build output, web content, and model output as untrusted.
- Give the planning sandbox no GitHub write credentials and no capability to modify the target
  worktree, execute repository scripts, commit, push, or open a pull request.
- Create the mutable execution sandbox fresh after approval at the approved base SHA.
- Keep GitHub App, CubeAPI, and model-provider secrets outside task inputs and image layers.
- Use CubeEgress domain/path/method policies and credential injection for the model endpoint and
  GitHub when supported.
- Deny production networks, cloud metadata, private/link-local ranges, and other sandboxes.
- Allow only the model endpoint, the scoped GitHub path, and repository-required package mirrors.
- Do not expose server-side observability or internal MCP tools to the Codex execution process.
- Redact secrets before logs and artifacts leave the sandbox.
- Enforce CPU, memory, disk, wall-time, model-call, and cost budgets outside the Codex process.
- Destroy or retain the sandbox according to task state and audit policy; a failed run cannot widen
  its own permissions.

## 11. Failure semantics

| Class | Meaning | Automation outcome |
|---|---|---|
| `infra_failed` | CubeAPI, sandbox, network proxy, credential broker, or worker failed | No code-quality conclusion; preserve evidence and route to operations/human |
| `execution_failed` | Codex process or structured-output contract failed | No PR unless a complete, reviewable diff is explicitly recovered by a human |
| `verification_failed` | A real local or CI check failed | Draft may remain for inspection; no readiness claim |
| `budget_exceeded` | Wall time, tokens, cost, steps, CPU, memory, or disk exceeded | Stop and route to human |
| `needs_human` | Ambiguous state or policy decision | No automatic retry or merge |
| `cancelled` | Authorized cancellation | Stop finalization; retain audit record |

Retries are limited to transport-level idempotent operations. The full coding run is not
automatically repeated in Phase 0. CI-driven repair is introduced as one bounded attempt in Phase 1.

## 12. Required checks and review

- Repository-owned CI checks are the merge authority.
- The expected source GitHub App is configured for sensitive required checks where supported.
- Open SWE's informational review check remains non-blocking until its conclusion semantics are
  separately hardened.
- Builder and reviewer use independent runs and do not share hidden reasoning.
- New commits invalidate or refresh review according to protected-branch policy.
- Only an authorized human can move from draft to merge.

## 13. Validation plan

### Unit tests

- Pilot issue admission always creates a read-only planning sandbox and invokes `AgentPlanner`.
- `TaskSpec` contains no implementation selector or `workflow_profile`.
- Static startup binding accepts only the configured Planner/Runner/Sandbox implementations and has
  no runtime fallback.
- Planning cannot create or mutate an execution worktree, and coding cannot start before approval.
- A valid `ApprovalGrant` binds TaskSpec, plan, base SHA, configuration, and policy digests.
- Changing any bound field invalidates approval.
- The approved execution request creates a fresh sandbox and starts Codex CLI inside it.
- Codex execution refuses missing, stale, or unauthorized repository approval.
- Control-plane planning capabilities cannot write, execute, commit, push, or create a PR.
- Command construction uses fixed paths and stdin; task text cannot become shell syntax.
- JSONL and final-schema parsing distinguish success, malformed output, truncation, and nonzero exit.
- Draft policy cannot be overridden.
- Infrastructure failures never produce verification failures.

### CubeSandbox integration smoke tests

Against the remote CubeAPI, using a disposable test template and repository:

1. Create a read-only planning sandbox through `SANDBOX_TYPE=e2b` and `E2B_API_URL`.
2. Clone/read/search the fixture repository and prove worktree writes, repository scripts, commit,
   push, and GitHub writes are denied.
3. Generate and persist a PlanArtifact, then destroy or quarantine the planning sandbox.
4. After a valid ApprovalGrant, create a fresh execution sandbox at the approved base SHA.
5. Execute a command and read/write a file.
6. Record `codex --version` and validate the pinned version.
7. Call `glm-5.2` through the configured endpoint without exposing the real key in the VM.
8. Run a no-change Codex task and parse JSONL output.
9. Run a small fixture change and collect its diff and check evidence.
10. Reconnect by execution-sandbox ID after restarting the Open SWE worker.
11. Exercise timeout, denied egress, invalid credential, and CubeAPI outage classifications.
12. Destroy the disposable sandbox and verify it cannot be reconnected.

SSH alias `my-sandbox` is an operations path for inspecting the CubeSandbox deployment; application
integration and acceptance use CubeAPI, not SSH command execution.

### End-to-end pilot checks

- Planning an unapproved issue cannot change repository files or run repository scripts.
- Approved issue creates exactly one task branch and one draft PR.
- PR body references matching TaskSpec, plan, and EvidenceBundle digests.
- Required-check failure prevents merge readiness.
- Agent credentials cannot mark ready, merge, or deploy.
- Worker restart preserves task status and sandbox identity.
- Twenty low-risk tasks produce the agreed business metrics.

## 14. Rollout and rollback

1. Prove the read-only planning policy with a fixture repository.
2. Build and preflight the Codex template.
3. Prove E2B compatibility against CubeAPI with disposable planning and execution sandboxes.
4. Enable Codex issue admission only for one fixture repository and authorized users.
5. Run internal synthetic tasks, then the 20-task pilot.
6. Expand to at most three repositories after reviewing evidence and cost.

Rollback disables Codex issue admission. It does not switch work to another coding path. Existing
sandboxes and audit records remain addressable by their stored IDs. No migration deletes task data.

## 15. Implementation constraint

The implementation plan must prefer existing Open SWE control-plane abstractions and the E2B
provider. It may add only the minimal `AgentPlanner` and `CodingRunner` contracts, static startup
bindings, `DeepAgentPlanner`, and `CodexCliRunner` required by this design. It may add a
CubeSandbox-specific provider only after a failing compatibility test identifies an unavoidable
provider-level difference. It must not add a dynamic plugin loader, marketplace, generic Plugin
SDK, per-task workflow profiles, Claude Code scaffolding, alternate adapters, or automatic fallback.
