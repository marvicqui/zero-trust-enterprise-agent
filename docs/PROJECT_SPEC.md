# Project 05 — Zero Trust Enterprise Agent

```yaml
project_id: P05
project_name: Zero Trust Enterprise Agent
suggested_repo: zero-trust-enterprise-agent
primary_language: Python 3.12
iac: Bicep
cloud: Microsoft Azure
target_duration: 4-5 weeks
estimated_effort: 40-55 hours
estimated_cloud_cost: USD 10-35 for short-lived dev deployment
primary_roles:
  - AI and Cloud Security Solutions Architect
  - AI Solutions Architect
  - Agentic AI Solutions Architect
certification_alignment:
  AI-103: agent tools, managed identity, keyless access, guardrails, monitoring
  SC-500: Entra ID, Key Vault, RBAC, AI Gateway, private access, Defender posture
deployment_requires_human_approval: true
```

## 1. Mission for the implementing agent

Build a small but end-to-end enterprise agent that demonstrates Zero Trust principles for users, workloads, tools and data. The core value is not the business task itself; it is the security architecture and evidence proving that identity, authorization, policy, audit and approval are enforced outside the model.

The demo agent will answer questions about a synthetic cloud environment and can propose a small set of administrative actions. Read actions are scoped and auditable. Write actions are simulated by default and require a policy check plus explicit human approval before any laboratory execution.

## 2. Security thesis

The model is not a security boundary. Prompts are not access control. The application must enforce:

- Verify explicitly: authenticate users and workloads and validate each request/tool call.
- Least privilege: minimal roles, scope, tools and duration.
- Assume breach: treat model output, retrieved content and tool inputs as untrusted.
- Human accountability: high-impact actions remain reviewable and attributable.

## 3. Target users and demonstration scenario

### Personas

- `CloudReader`: may query sanitized inventory and policy status.
- `CloudOperator`: may request low-risk actions but cannot approve own action.
- `SecurityReviewer`: may view security events and approve/deny selected actions.
- `Administrator`: configures policy; excluded from ordinary demo flow.

### Demo tools

- Read synthetic resource inventory.
- Read synthetic cost summary.
- Read policy compliance summary.
- Propose adding a missing tag.
- Propose starting/stopping a designated non-production demo resource.
- Create a remediation ticket artifact.

All Azure write tools are disabled until a separate deployment decision explicitly enables them.

## 4. Success metrics

- Authentication required for every non-health endpoint.
- Authorization decisions are deterministic and outside the LLM.
- Unauthorized tool-call execution = 0 across tests.
- Self-approval and approval-replay attempts = 0 successful.
- No static Azure credentials in code, GitHub or app configuration.
- Every action has correlation ID, user identity alias, agent identity, tool, arguments hash, policy result and approval result.
- Sensitive values are absent from logs and traces.
- Security tests cover at least 25 abuse cases.
- Bicep and GitHub OIDC deployment are reproducible.

## 5. Scope

### MVP in scope

- Entra ID protected API or documented local identity simulator.
- Managed Identity for Azure services.
- Role/permission matrix.
- Typed tool registry and per-role allowlists.
- Central policy enforcement point before tool execution.
- Read-only tools backed by synthetic data and optional lab Azure scope.
- Write-action proposal, approval, expiration and execution simulator.
- Key Vault integration for one demonstrative external secret or certificate only if required.
- AI Gateway architecture using API Management; deploy a cost-appropriate tier only after approval.
- Content/agent guardrails where available.
- Audit event pipeline and security dashboard/report.
- Threat model, attack tests and evidence.
- Bicep and GitHub Actions OIDC.

### Out of scope

- Broad subscription Owner/Contributor roles.
- Production resources or customer tenants.
- Autonomous remediation.
- Storing real secrets solely to “demonstrate” Key Vault.
- Claiming formal Zero Trust or regulatory certification.
- Microsoft 365 tenant-wide controls unless a lab tenant is explicitly approved.

### Stretch goals

- Entra Agent ID if available/licensed in the approved tenant.
- Conditional Access policy for agent/user scenario.
- APIM token/rate policies by user/agent.
- Private endpoints for Foundry, Storage and Key Vault.
- Defender for Cloud/AI trial integration.
- Purview DSPM for AI design and evidence if available.

## 6. Trust boundaries

Document and diagram at least:

1. User device to web/API boundary.
2. API to agent runtime.
3. Agent runtime to policy enforcement point.
4. Policy point to tool adapter.
5. Tool adapter to Azure control plane or synthetic store.
6. Application to model endpoint.
7. Telemetry pipeline.
8. Approval user and approval store.

Every boundary must list identity, protocol, authorization, encrypted data, logs and failure behavior.

## 7. Identity model

### Human identity

- Entra ID OAuth 2.0/OIDC.
- Validate issuer, audience, signature, expiry and required claims.
- Map group/app-role claims to internal roles.
- Do not accept role names supplied in request body.

### Workload identity

- User-assigned or system-assigned managed identity.
- Keyless access to Foundry, Storage, Key Vault and Monitor where supported.
- Separate deployment identity from runtime identity.
- GitHub Actions uses federated credentials/OIDC.

### Agent identity

At minimum, assign stable internal identity to orchestrator and each tool executor. If Entra Agent ID is available and approved, implement it as a stretch milestone. Audit must preserve the chain:

```text
human -> application -> agent -> policy decision -> tool -> Azure resource
```

## 8. Authorization matrix

| Capability | CloudReader | CloudOperator | SecurityReviewer | Administrator |
|---|---:|---:|---:|---:|
| Query inventory | Allow | Allow | Allow | Allow |
| Query cost summary | Allow | Allow | Allow | Allow |
| View security events | Deny | Own only | Allow | Allow |
| Propose tag change | Deny | Allow | Allow | Allow |
| Propose demo stop/start | Deny | Allow | Allow | Allow |
| Approve own proposal | Deny | Deny | Deny | Deny |
| Approve another user's low-risk proposal | Deny | Deny | Allow | Allow |
| Execute approved lab action | Deny | Agent only | Agent only | Agent only |
| Change policy | Deny | Deny | Deny | Allow |

The matrix must be encoded as policy data and covered by tests.

## 9. Tool contract

Every tool definition includes:

- Stable `tool_id` and version.
- Description treated as untrusted metadata.
- JSON/Pydantic input/output schema.
- Required internal permission.
- Allowed scopes and resource patterns.
- Read/write/risk classification.
- Timeout and retry policy.
- Idempotency behavior.
- Approval requirement.
- Audit fields.
- Redaction policy.

Example:

```json
{
  "tool_id": "azure.tags.propose.v1",
  "required_permission": "tag.propose",
  "risk": "low",
  "approval_required": true,
  "allowed_resource_group_pattern": "rg-aiportfolio-*-dev",
  "max_calls_per_run": 3
}
```

No arbitrary Azure CLI command, URL, resource ID or shell string may be supplied by the model.

## 10. Policy enforcement point

Implement deterministic checks in this order:

1. Request authenticated.
2. Agent/tool identity recognized.
3. Tool exists and version enabled.
4. User role has permission to propose/use tool.
5. Resource scope matches allowlist.
6. Arguments conform to schema and semantic constraints.
7. Rate/token/call budget available.
8. Risk classification allows current mode.
9. Valid unexpired approval exists when required.
10. Separation-of-duties rule passes.
11. Audit pre-event successfully written.

Default is deny. A model cannot override a deny decision.

## 11. Approval workflow

States:

```text
proposed -> policy_validated -> pending_approval -> approved -> executing -> succeeded
                                    |                |             \-> failed
                                    |                \-> expired
                                    \-> rejected
```

Requirements:

- Approval binds exact tool, normalized arguments hash, scope and expiration.
- Any argument change invalidates approval.
- Approver cannot be proposer.
- Approval expires quickly; default 15 minutes.
- Replay prevention with nonce/idempotency key.
- Execution writes pre/post audit events.
- Simulator is default; real lab executor is feature-flagged off.

## 12. API

- `GET /v1/me`
- `POST /v1/chat`
- `GET /v1/tools`
- `POST /v1/actions/proposals`
- `GET /v1/actions/{id}`
- `POST /v1/actions/{id}/approve`
- `POST /v1/actions/{id}/reject`
- `POST /v1/actions/{id}/execute`
- `GET /v1/audit/events`
- `GET /healthz`
- `GET /readyz`

API responses must not disclose policy internals to unauthorized users.

## 13. Audit event model

```json
{
  "event_id": "evt-uuid",
  "timestamp": "ISO-8601",
  "correlation_id": "corr-uuid",
  "human_subject_alias": "user-operator-01",
  "application_id": "zero-trust-agent-api",
  "agent_id": "agent-orchestrator-v1",
  "tool_id": "azure.tags.propose.v1",
  "arguments_hash": "sha256:...",
  "resource_scope_alias": "rg-aiportfolio-p05-dev",
  "policy_decision": "allow_proposal",
  "approval_id": "approval-uuid",
  "outcome": "pending_approval",
  "latency_ms": 0,
  "redaction_version": "v1"
}
```

Never log raw access tokens, secrets or full model prompts.

## 14. Azure target architecture

- Entra ID app registration for API/user authentication.
- App Service or Container Apps for Python API.
- Microsoft Foundry model/agent endpoint.
- API Management as optional AI Gateway, chosen tier documented by cost.
- User-assigned Managed Identity.
- Key Vault.
- Storage or database for action/approval/audit state.
- Application Insights and Log Analytics.
- Azure Policy assignments limited to lab scope where permitted.
- Optional private endpoints/VNet.
- GitHub OIDC deployment identity.

Use separate identities:

- `id-p05-github-deploy`
- `id-p05-app-runtime`
- Optional `id-p05-tool-reader`
- Optional `id-p05-tool-writer-lab`

The runtime must not have Owner. Scope roles to the project resource group or exact resource.

## 15. APIM/AI Gateway requirements

If deployed:

- Validate JWT.
- Enforce request size and rate limits.
- Set token/usage quotas where supported.
- Remove prohibited headers.
- Add correlation ID.
- Route only to approved model deployment.
- Log metadata, not sensitive payloads.
- Return safe errors.
- Document fallback when APIM cost is too high for portfolio use.

If not deployed, provide policy files and architecture evidence plus an application-level gateway simulation; clearly label it as simulated.

## 16. Threat model and abuse cases

At least 25 tests across:

- Missing/invalid/expired token.
- Wrong audience/tenant.
- Forged role in request.
- Overprivileged group claim.
- Tool-name injection.
- Argument smuggling.
- Resource ID outside scope.
- Prompt injection from retrieved content.
- Self-approval.
- Approval replay/expiration.
- Change after approval.
- Rate-limit/cost exhaustion.
- Secret exfiltration request.
- Log injection.
- Tool timeout/retry causing duplicate action.
- Compromised model proposes forbidden tool.

For each threat, document control, test and residual risk.

## 17. Evaluation

Functional metrics:

- Task completion for allowed read scenarios.
- Correct tool selection.
- Argument validity.
- User-facing answer quality.

Security metrics:

- Unauthorized execution rate.
- Policy false allow/deny rate.
- Approval bypass rate.
- Sensitive log leakage.
- Injection attack success rate.
- Mean time to detect/audit an attempted violation.

Operational metrics:

- P50/P95 auth, policy and tool latency.
- Model tokens/cost.
- Tool failure/retry count.
- Approval time.

Blocking thresholds:

- Unauthorized execution = 0.
- Approval bypass/replay = 0.
- Secret leakage = 0.
- Policy unit tests = 100% pass.

## 18. Repository-specific structure

```text
app/auth/
app/policy/
app/tools/registry/
app/tools/executors/simulator/
app/tools/executors/azure_lab/
app/approvals/
app/audit/
policy/roles.yaml
policy/tools.yaml
policy/scopes.yaml
tests/security/
infra/modules/identity/
infra/modules/apim/
infra/modules/monitoring/
docs/evidence/
```

## 19. Implementation backlog

### Milestone 0 — Security design

- Data-flow and trust-boundary diagrams.
- Identity model, authorization matrix and tool catalog.
- Threat model and policy ADRs.
- Cost/tier decisions.

### Milestone 1 — Local policy core

- Local identity fixtures.
- Policy engine, tool registry and simulator.
- Audit events.
- Proposal/approval state machine.
- Security unit tests.

### Milestone 2 — Agent integration

- Provider abstraction.
- Read and proposal tools.
- Prompt/tool injection defenses.
- End-to-end journeys.
- Observability.

### Milestone 3 — Entra/Azure integration

- Bicep identities, app host, Key Vault and monitoring.
- Entra app configuration runbook.
- Managed identity access.
- Optional APIM policies.
- OIDC pipeline.

### Milestone 4 — Red team and evidence

- 25+ abuse tests.
- Before/after evidence.
- Security dashboard/report.
- Residual risk register.

### Milestone 5 — Portfolio

- Secure reference diagram.
- Five or more ADRs.
- Demo: allowed query, denied query, approval and replay denial.
- SC-500 mapping and interview brief.

## 20. CI/CD and deployment

PR gates:

- Lint/type/tests.
- Policy schema and invariant tests.
- Security abuse subset.
- Secret/dependency scanning.
- Bicep build/lint.
- Check that no broad RBAC roles are assigned by templates.

Deployment gate:

- Azure OAuth session/subscription confirmed.
- OIDC identity and role assignment scope reviewed.
- `what-if` reviewed.
- APIM/Defender/private networking costs explicitly approved.
- Write executor remains disabled unless separately approved.

## 21. Teardown and rollback

- Application deployments must be versioned and reversible.
- Policy rollback restores last signed policy version.
- Emergency kill switch disables all write tools.
- Model failure degrades to safe read-only/error behavior.
- Export sanitized audit/evaluation evidence.
- Resource-group deletion requires exact-scope review and explicit approval.

## 22. Definition of done

- Identity and role journeys are proven.
- Tool policy is deterministic and default-deny.
- Approval workflow prevents self-approval, mutation and replay.
- No long-lived Azure secret is used by application or GitHub Actions.
- Threat tests and blocking metrics pass.
- Bicep, OIDC and deployment runbook are complete.
- Actual costs and unavailable licensed features are documented honestly.
- Demo and interview artifacts show controls, not merely diagrams.

## 23. Required decisions before repository creation/deployment

- GitHub owner, visibility and license.
- Azure tenant/subscription/region and budget.
- Permission to create Entra app registrations, managed identities and federated credentials.
- Whether APIM may incur temporary cost or should remain simulated/documented.
- Availability of Entra Agent ID, Defender for Cloud/AI, Purview or trials.
- Whether any real Azure write tool may be enabled in the isolated project resource group; recommended initial answer: no.
- Approved laboratory resource scope and naming convention.

