# Zero Trust Enterprise Agent

A reference implementation proving that enterprise agent identity, authorization, tool policy, human approval, audit, and cost controls are enforced outside the model.

## Status

**Specification phase.** Azure write tools are disabled by design until an isolated laboratory scope is separately approved.

## Planned capabilities

- Entra ID human authentication and managed workload identity.
- Deterministic role and tool authorization.
- Typed tool registry with scope, risk, budgets, and default-deny policy.
- Separation-of-duties approval workflow with expiry and replay protection.
- Tamper-evident action/audit metadata.
- GitHub Actions OIDC and Bicep deployment.
- Optional APIM AI Gateway, private networking, Entra Agent ID, and Defender evidence when available and approved.

## Start here

1. Read [AGENTS.md](./AGENTS.md) and [CLAUDE.md](./CLAUDE.md).
2. Read the complete [project specification](./docs/PROJECT_SPEC.md).
3. Build the local policy engine and simulator before any Azure integration.

## Safety

The model is never an authorization boundary. Real cloud actions require deterministic policy, human approval, isolated scope, and explicit enablement.

## License

MIT. See [LICENSE](./LICENSE).
Zero Trust reference implementation for identity-aware and policy-governed enterprise agents
