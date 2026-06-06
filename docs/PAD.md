# AI Task Capsule — Product and Architecture Design

## 1. Product Definition

AI Task Capsule is a one-time, permission-scoped, auditable local AI task execution session.

A creator defines a task in the cloud — including its goal, the description visible to the recipient, budget, expiration, and capability scope — and the system issues a one-time task token. The recipient runs a local executor, reviews the task description, selects an authorized workspace, and lets the executor run an AI agent within that workspace. When the task finishes, the executor generates a report, the token is revoked, and the local process exits.

It is not remote control software, and not an open-ended chat agent. Its core properties are:

```text
One-time task
Fixed objective
Local authorization
Cloud governance
Local execution
Expiration after completion
```

## 2. The Problem It Solves

The core problem AI Task Capsule addresses is how to safely hand an AI task to someone else's computer for execution.

Typical scenarios include software diagnostics, environment information collection, configuration checks, log analysis, project analysis, controlled automated fixes, one-time customer support, and reproducing and investigating open-source issues.

Its value is not generic desktop automation. The value is packaging a task into a short-lived, transparent, controlled execution session, so the recipient knows clearly what it will do, where it can operate, when it ends, and what the final result is.

## 3. Users and Roles

### Creator

The person who creates the task — possibly a developer, support engineer, consultant, team administrator, or open-source maintainer.

The creator defines the task objective, the visible task description, the default capability scope, budget and expiration, model configuration, and whether execute-class actions are allowed.

### Recipient

The person who runs the local executor.

The recipient does not need a cloud account and does not need to know any model API key. The recipient only needs to run the executor, review the task description, select an authorized workspace, and wait for the task to finish.

The recipient always controls the local authorization boundary. This is a hard constraint of the product: the cloud can define tasks, provide model access, enforce budgets, and revoke tokens, but it cannot cross the workspace scope the recipient has approved locally.

### Cloud User

Someone who can sign in to the cloud console — for example an Owner, Admin, Creator, or Viewer.

Cloud users and local recipients are two separate concepts. Running a local task does not imply signing in to the cloud console.

## 4. Product Flow

The standard lifecycle is:

```text
Creator creates a task
Cloud issues a one-time task token
Recipient runs the local executor
Executor fetches the task manifest and verifies its signature
Executor displays the task description and capability scope
Recipient selects and authorizes a workspace, choosing an access mode (read-only / workspace-write / full-access)
Executor constrains the local agent runtime process under an OS-native sandbox policy
Local agent runtime executes the task
Executor asks the recipient questions or requests additional workspace authorization when needed
Executor generates a report
Executor syncs events and report to the cloud
Task completes, token is revoked, local executor exits
```

The task should not remain resident, run as a background service, update silently, or keep running without the recipient's awareness.

Handling of abnormal paths (network loss, mid-session revocation, crashes, irreversible actions) is defined in Sections 8 and 12.

## 5. Threat Model and Trust Assumptions

The security design rests on explicit trust assumptions. The following lists each party's trust level and the corresponding boundary.

### Trust Assumptions

- **Cloud control plane**: Trusted. Responsible for task definition, token issuance and revocation, budgets, and audit.
- **Transport link**: Untrusted. All communication is over TLS, and all upstream events and reports are signed (see Section 9).
- **Recipient's machine**: Semi-trusted. The recipient voluntarily runs the task, but their operating system, network, and the executor binary are all under the recipient's control.
- **Local executor binary**: Runs on the recipient's side. The signing mechanism can guarantee "the content comes from this session and was not tampered with on the transport link," but it **cannot** guarantee that the recipient has not modified the local binary, forged local events, or tampered with a report and re-signed it with a legitimate key. This is a structural limitation, not a defect, and must be explicitly accepted.
- **Sandbox boundary**: Local workspace isolation is enforced by OS-native mechanisms; the security boundary is the host kernel, not hardware virtualization. It prevents the agent's accidental escapes and mistaken operations, but does not defend against kernel-level sandbox escapes (kernel 0-days, Landlock privilege escalation, seccomp filter gaps). The latter is out of the threat model.

### Main Threats and Mitigations

- **Agent accessing or modifying the filesystem outside the authorized scope** → Enforced workspace isolation via an OS-native sandbox (see Section 6); the sandbox intercepts out-of-bounds reads/writes at the filesystem level, and shell child processes are equally constrained.
- **Local executor obtaining a real provider API key** → The executor never holds a real key, only a task-scoped virtual key; all model calls go through the cloud proxy (see Section 7).
- **Token replay** → The one-time token records a `jti`; the server enforces one-time use and replay checks.
- **Tampering with events or reports in transit** → Upstream content is signed and verified by the cloud.
- **Runaway loops exhausting local resources** → The executor sets hard limits on execution duration, process memory/CPU/process count (see Section 12); cloud LiteLLM caps token consumption with a budget.
- **Sensitive data exfiltrated via the model proxy** → See the note on read-class operations in Section 6.

### Explicitly Out of the Threat Model

A recipient actively colluding with a malicious creator, a recipient tampering with the local executor, physical access to the recipient's machine, and kernel-level sandbox escapes are all outside the product's protection scope.

## 6. Security Model

### Triple Authorization

An action is allowed if and only if all three of the following hold simultaneously:

```text
The cloud task capability allows the action
AND the local executor safety policy allows the action
AND the user-authorized workspace scope allows the action
```

### Enforced Implementation of Workspace Isolation

The product's security boundary does not depend on the prompt; it depends on OS-level isolation. This is the core of the design and must be grounded in a concrete mechanism.

The enforcement mechanism uses the same architecture as Codex CLI and Cursor: an **OS-native sandbox**, which does not require the recipient to install Docker or any container runtime. The local agent runtime process has OS-level filesystem and network policies applied to it at startup, and shell child processes spawned by the agent are equally constrained. As a result, the "workspace boundary" is no longer a soft constraint like path-prefix validation that can be bypassed by `..`, symlinks, or shell commands — it is enforced by kernel mechanisms at the syscall level.

Using OpenHands's unisolated `LocalRuntime` directly (in-process operations against the host filesystem and shell, where the agent can access the entire machine) is explicitly prohibited. The local agent runtime must run under a sandbox policy.

#### Platform Mechanisms

The executor invokes the platform's native sandbox mechanism on each platform, unified behind a single adapter interface:

```text
Linux: Landlock LSM (filesystem access control, kernel 5.13+, no root required) + seccomp-BPF (intercepts outbound syscalls such as connect, bind, sendto to control the network). A ready-made library such as sandlock can be used directly, or a codex-linux-sandbox-style helper can be wrapped.
macOS: Seatbelt (via /usr/bin/sandbox-exec), dynamically generating a default-deny SBPL profile per workspace at runtime.
Windows: Restricted token + ACLs + firewall rules. Weaker isolation than the above two; a known platform limitation.
Soft-constraint fallback: When the above mechanisms are unavailable, fall back to tool-layer path validation + action classification. This mode is a soft constraint; the UI must clearly inform the recipient that "isolation is not enforced in the current mode," and the threat model treats it as not defending against an adversarial recipient.
```

Before applying restrictions, the executor applies a "no new privileges" setting equivalent to `prctl(PR_SET_NO_NEW_PRIVS)` (Linux), ensuring the agent and its child processes cannot gain additional privileges. Sensitive subpaths within the authorized workspace — such as `.git` and the executor's own config directory — are set read-only by default to prevent the agent from corrupting version history or its own configuration.

#### Unified Policy Layer and Dynamic Expansion

The executor maintains a unified `SandboxPolicy` describing the set of writable root directories, network access level, and constraint flags, which the adapter layer translates into platform-specific enforcement rules. This is the same pattern as the product's existing Model Gateway Adapter and agent runtime adapter — business logic faces only the unified interface and does not depend directly on each platform's low-level API.

When the agent needs to access a directory outside the authorized scope during exploration, the sandbox intercepts the operation and triggers an escalation flow: the executor presents the request to the recipient, and after the recipient approves, the executor widens the policy and retries. This realizes the "run freely within the fence, only ask when crossing it" interaction — preserving a hard boundary while avoiding per-action prompts. Compared with per-command confirmation, this pattern significantly reduces agent interruptions.

### Capability Model and Access Modes

The capability model is deliberately simple and ultimately resolves to three sandbox access modes (corresponding to Codex's read-only / workspace-write / danger-full-access):

```text
read-only: No writes anywhere, network off. Corresponds to tasks needing only Read.
workspace-write (default): Writes to the authorized workspace and its configured roots, network off by default. Corresponds to ordinary tasks needing Execute.
full-access: No filesystem restrictions. Available only when the recipient explicitly chooses it, with a strong UI warning.
```

When creating a task, the cloud declares the minimum mode the task requires and the suggested workspace scope. When running the executor, the recipient can accept, narrow (e.g. downgrade workspace-write to read-only), or adjust across multiple directories — but cannot be forced by the cloud into a mode broader than what the recipient approved.

Within the authorized workspace and within the range allowed by the chosen mode, ordinary reads, writes, and necessary operations proceed without per-action prompts; stepping outside the workspace or the chosen mode triggers the escalation flow.

### Read-Class Operations Are Not Harmless

One point needs to be explicit: read-only mode is not inherently safe. If credential files, `.env`, private keys, etc. exist within the authorized workspace, reading them and sending them upstream via the model proxy is itself a form of data exfiltration. Therefore:

- The recipient should be warned about sensitive content that may exist within the authorized scope and decide the authorization boundary accordingly.
- Content sent upstream via the model proxy can optionally pass through sensitive-information scanning or redaction (roadmap item).

The fundamental mitigation here remains workspace authorization — the recipient controls which directory the agent can see and in which mode it accesses it.

### The Prompt Is Not a Security Secret

The fixed task prompt is generated and signed by the cloud, and the executor runs the task accordingly; the product provides no way for the recipient to freely modify the task prompt. But the prompt should not be treated as a security secret. The real security boundary comes from OS-sandbox-enforced local workspace isolation, local executor hard rules, token expiration, and cloud-side budget enforcement.

## 7. System Architecture

The system consists of three main components: the cloud control plane, the local executor, and the model proxy.

### Cloud Control Plane

Responsible for account and workspace management, task creation and state management, issuance and revocation of one-time task tokens, task manifest generation and signing, model proxy configuration, budget and expiration control, and event, log, report, and audit records.

The cloud does not run the main agent loop and does not deliver local actions step by step.

### Local Executor

Responsible for fetching the task with the task token, verifying the manifest signature, displaying the task description and capability scope, requesting an authorized workspace from the recipient, starting and constraining the local agent runtime under an OS sandbox policy, displaying progress and necessary questions, recording local audit logs, generating and opening the final report, syncing (signed) events and reports to the cloud, and exiting after the task ends.

The executor is also responsible for handling network anomalies and recovery (see Section 8) and for enforcing local resource limits (see Section 12).

### Model Proxy

The model proxy runs in the cloud. The local executor holds no real provider API key; all model access goes through the cloud model proxy. The proxy is responsible for task token validation, budget checks, expiration checks, revocation checks, model routing, provider key management, and audit records.

The model proxy is implemented with LiteLLM Proxy, acting as the cloud LLM gateway, forwarding requests to real providers and offering an OpenAI-compatible API, provider routing, streaming, virtual keys, budget control, and usage tracking.

The local executor connects only to the cloud model proxy and never directly to any provider. The cloud wraps LiteLLM's management operations through a Model Gateway Adapter so that task, executor, and audit logic do not depend on LiteLLM's internal API shape.

The local executor connects to the model proxy through the OpenHands Agent SDK's `LLM` configuration. The task manifest includes the LLM configuration for this session:

```text
model: the model or LiteLLM model alias allowed for this task
base_url: the cloud LiteLLM Proxy address
api_key: the task-scoped LiteLLM virtual key
stream: whether streaming is enabled
```

The executor uses these values to create an OpenHands `LLM` instance and passes it into the local agent runtime.

## 8. Network Anomalies and Recovery

The OpenHands Agent SDK's session state is event-sourced and can be replayed for recovery, but logic such as "automatically reconnect and resume after the model proxy disconnects" is outside the SDK's scope and is the executor's responsibility to implement.

The following behaviors are defined:

- **Model call failure/timeout**: The executor retries a limited number of times with a backoff strategy. Beyond the limit, it marks the current agent run as failed, records an event, presents it to the recipient, and lets the recipient decide to retry or abort.
- **Disconnection from the cloud control plane**: Events and reports are buffered locally and re-sent (signed) after the connection recovers. If the heartbeat timeout exceeds a threshold, the executor enters a paused state and does not continue executing Execute-class actions.
- **Executor restart after a crash**: Whether safe recovery is possible is decided based on the locally persisted ConversationState. When unfinished Execute-class actions are involved, no automatic replay occurs by default; the recipient is prompted to confirm.
- **Token revoked mid-execution**: Upon receiving the revocation notice, the executor immediately stops dispatching new actions, safely terminates the current action as soon as possible, generates a report up to that point, and then exits.

## 9. Data, Audit, and Signing

The database is SQLite. Main entities include `workspaces`, `users`, `memberships`, `sessions`, `task_tokens`, `events`, `local_logs`, `reports`, `audit_logs`, and `model_usage`.

Events are append-only in spirit:

```text
task.created
token.issued
session.started
workspace_access.granted
agent_run.started
local_event.received
agent_run.completed
agent_run.failed
report.generated
session.finished
token.revoked
```

A small number of snapshot tables may be maintained to display current task state efficiently.

### Upstream Content Signing

All events and reports uploaded by the executor are signed and stored by the cloud only after signature verification. The signing key is bound to the task session (it may reuse the task-scoped credential, or a separate session signing key may be issued), with a mechanism similar to JWT signature verification.

The guarantee provided by the signature is consistent with the threat model: it guarantees that the upstream content comes from this session and was not tampered with in transit; it does not guarantee that the executor running on the recipient's machine has not been modified by the recipient. This boundary is explained in Section 5.

## 10. Accounts, Workspaces, and OIDC

The cloud supports accounts and workspaces, keeping the permission system only as complex as the product requires. The product supports single-Owner mode and uses a workspace-based multi-user data model.

### Roles

```text
Owner: manages the workspace, OIDC, model configuration, budgets, members, and all tasks
Admin: creates and revokes tasks, views all tasks, sessions, and audit records
Creator: creates tasks, views tasks and reports they created
Viewer: read-only access to authorized tasks, statuses, and reports
```

Owner and Creator are the core roles; Admin and Viewer support team collaboration and read-only audit scenarios.

### OIDC

The cloud supports optional OIDC. There are two authentication modes: `local` (a local administrator account for self-hosting and small teams) and `oidc` (Google Workspace, Microsoft Entra ID, GitHub, Okta, Auth0, or another standard OIDC provider).

OIDC is used for cloud console login and team identity management; it is not used for local executor authentication.

### Token Boundary

There are two distinct token types: the console login session (used by creators, administrators, and team members) and the task session token (used by the local executor).

The task session token is issued and revoked by the product and contains `task_id`, `session_id`, `workspace_id`, `expires_at`, `audience`, and `jti / nonce`. The token does not contain the real prompt, model API key, or sensitive configuration. The server records the `jti` for one-time use, revocation, expiration checks, and audit correlation.

## 11. Credential Model

After a task is created, the cloud creates a LiteLLM virtual key for the session, allowing access only to the models configured for that task and constrained by budget, expiration, and revocation state. When the task completes, is cancelled, expires, or is revoked by an administrator, the cloud revokes both the task token and the corresponding virtual key.

What the local executor receives is a task-scoped model proxy credential, not a real provider API key. The two credentials have separate purposes:

```text
Task token: accesses Task Capsule cloud APIs to fetch the manifest, sync events, upload reports, and query session status
LiteLLM virtual key: used only for model calls, constrained by model scope, budget, expiration, and revocation state
```

The two credentials share a lifecycle but have separate purposes. The executor first uses the task token to fetch and verify the signed task manifest, then obtains the virtual key and model proxy configuration from the manifest. The executor never reads real provider API keys from environment variables, config files, or user input.

## 12. Resource Limits and Lifecycle Boundaries

### Local Resource Limits

The cloud LiteLLM budget covers only token consumption. Local resources are enforced by the executor:

- A cap on total session execution duration.
- CPU, memory, and process-count quotas for the agent runtime process (applied via the sandbox or OS resource limits).
- A step/iteration cap per agent run to prevent runaway loops.

If any limit is exceeded, the executor safely terminates the task, generates a report up to that point, and exits.

### Destruction Semantics

"Expiration/destruction after completion" means:

- The executor process exits itself.
- The agent runtime process inside the sandbox and its child processes terminate; the sandbox policy lapses when the process ends.
- The cloud revokes the task token and LiteLLM virtual key.

It does **not** include cleaning up files produced by the task within the workspace. The workspace is a directory on the recipient's host machine; changes the agent made there persist, and the recipient reviews and deletes them at their own discretion. On exit, the executor should inform the recipient of the workspace location and a list of artifacts produced, so the recipient can decide whether to keep or delete them.

Once an irreversible Execute-class action (delete, install, external side effect) has occurred, "expiration" is meaningless for it. For such actions, the executor should keep an explicit record before execution and, where necessary, ask the recipient to confirm.

## 13. Communication Model

The local executor initiates outbound connections to the cloud by default and exposes no local service that external clients can connect to.

```text
executor -> cloud: fetch the task manifest
executor -> cloud: call the model proxy
executor -> cloud: sync events, logs, reports, heartbeat, and completion status (signed)
cloud  -> executor: revocation, stop, or status-change notification
```

Communication uses HTTP POST and polling. SSE may be used for revocation, administrator stop, or status-change notifications, but not as a step-by-step action delivery channel. The cloud does not deliver step-by-step actions to the executor.

## 14. Technology Choices

The technology choices are organized around the complete product shape, prioritizing consistency across the task lifecycle, workspace authorization, model access, auditability, and the local execution experience.

```text
Cloud backend: Python
Cloud UI: NiceGUI
Local executor: Python + PySide6
Local agent runtime: OpenHands Agent SDK (LocalRuntime, placed under an OS sandbox policy)
Local sandbox: OS-native mechanisms (Linux Landlock+seccomp / macOS Seatbelt / Windows restricted token), unified behind a Sandbox Adapter
Database: SQLite
Model access: LiteLLM Proxy
Local packaging: PyInstaller
```

### LiteLLM Proxy

LiteLLM runs as an independent service rather than a library embedded inside the Task Capsule cloud application. The cloud therefore consists of two services:

```text
Task Capsule App: the business control plane for tasks, accounts, tokens, audit, the console, and LiteLLM management
LiteLLM Proxy: the model gateway, responsible for model forwarding, provider keys, virtual keys, budgets, and usage
```

This separation keeps responsibilities clear: the business lifecycle is decoupled from model access control, a LiteLLM failure does not directly take down the console or audit system, and maintenance, scaling, and operations remain clearer.

LiteLLM is responsible for providing an OpenAI-compatible endpoint, managing real provider keys, creating short-lived virtual keys for task sessions, restricting available models, enforcing budgets and usage tracking, supporting streaming, and routing to various providers.

### Model Gateway Adapter

Cloud business logic does not call LiteLLM internals directly. The Model Gateway Adapter wraps `create_session_key`, `revoke_session_key`, `get_session_usage`, `get_base_url`, and `list_allowed_models`; LiteLLM's management API calls, virtual key operations, and usage queries are all contained within this adapter layer.

### Sandbox Adapter

Local workspace isolation is unified behind a Sandbox Adapter layer, so the executor and agent runtime do not depend directly on each platform's low-level sandbox API. The adapter interface is constrained as follows:

```text
apply_policy(workspace_roots, mode, network): applies filesystem/network policy to the current process and its children
widen_policy(additional_root, mode): adds writable/readable roots at runtime (used by the escalation flow)
detect_capability(): probes the strongest mechanism available on the current platform and decides between enforced isolation and soft-constraint fallback
```

Concrete implementations are dispatched per platform: Linux preferentially uses sandlock or a codex-linux-sandbox-style helper (Landlock+seccomp), macOS generates a Seatbelt SBPL profile and calls `sandbox-exec`, Windows uses restricted tokens and ACLs, and when none is available it falls back to the tool-layer soft constraint. Each platform is a thin adapter, not an isolation implementation built from scratch.

### Why OpenHands Agent SDK

The OpenHands Agent SDK fits this product's local execution needs. It is designed around workspace agents and provides file editing, terminal execution, and task tracking, making it suitable as the local agent runtime. The product uses its `LocalRuntime` (in-process execution, not requiring the recipient to install a container) but does **not** rely on the SDK to provide isolation itself — isolation is enforced on the runtime process by the outer OS sandbox (the Sandbox Adapter). Compared with using the OpenAI Agents SDK in the cloud, OpenHands removes the need to build a custom local tool execution layer.

To reduce coupling to the SDK's evolution, the local agent runtime should be connected to the executor through an adapter interface (symmetric with the Model Gateway Adapter and Sandbox Adapter), so that task and audit logic do not depend directly on OpenHands's internal API shape.

### Positioning of the OpenAI Agents SDK

The OpenAI Agents SDK is not used as the main agent loop. The product's main execution environment is the recipient's locally authorized workspace. Running the main loop in the cloud would push the system back toward a "cloud delivers actions, local implements tools" architecture, which does not match this design. The cloud does not take on local workspace agent runtime responsibilities.

## 15. Local UI

The local UI is simple, explicit, and trust-oriented. Main screens: task description, workspace authorization, execution progress, the necessary-question dialog, and the final report.

The UI does not need a complex chat interface. The recipient's main interactions are reviewing the task, selecting a workspace, answering necessary questions, viewing the report, and stopping the task. On first run, the UI should explain the meaning of workspace authorization, the isolation mode the current platform uses (enforced isolation or soft-constraint fallback), and the consequences of the chosen access mode (read-only / workspace-write / full-access).

## 16. Cloud UI

The cloud UI is implemented with NiceGUI. Main pages: task creation, task list, task detail, session status, events and audit records, report viewer, token revocation, model and budget configuration, and account and OIDC configuration. The cloud UI does not use a separate frontend framework; NiceGUI is the formal console implementation.

## 17. One-Sentence Definition

```text
AI Task Capsule is a one-time, workspace-authorized, cloud-governed, locally executed AI task session that expires after completion.
```

It is not remote control software. It is a transparent, short-lived, auditable, user-scoped local AI task executor.
