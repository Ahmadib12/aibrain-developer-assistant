# AIBrain safe-change checklist

Use this checklist for implementation, code review, architecture changes, and release preparation.

## Before changing code

- [ ] Confirm the task and expected behavior.
- [ ] Inspect the current branch and working tree.
- [ ] Read the relevant implementation, tests, and documentation.
- [ ] Identify affected users, tenants, data stores, external services, and trust boundaries.
- [ ] Identify whether the change introduces a side effect or handles sensitive data.
- [ ] Check whether an existing interface or pattern should be reused.

## Authentication and authorization

- [ ] Authentication is not confused with authorization.
- [ ] Authorization is checked server-side for every protected operation.
- [ ] User and tenant ownership are enforced at the data-access boundary.
- [ ] Permission scope matches the exact action and resource.
- [ ] Consequential actions require explicit, current authorization.
- [ ] Agent activation or task assignment is never treated as permission.
- [ ] Revoked, expired, altered, or mismatched authorization is rejected.
- [ ] Tests cover unauthorized and cross-tenant access.

## Secrets and privacy

- [ ] No API keys, passwords, private keys, tokens, or credentials are committed.
- [ ] Secrets are loaded from appropriate secret configuration.
- [ ] Logs and errors do not expose secrets or unnecessary personal data.
- [ ] Data collection is minimized.
- [ ] Retention, deletion, and access rules are considered.
- [ ] Test fixtures use synthetic data.

## Provider architecture

- [ ] Core contracts remain provider-neutral.
- [ ] Vendor-specific logic stays inside an adapter or integration boundary.
- [ ] Timeouts and retries are bounded.
- [ ] Fallback behavior is explicit and observable.
- [ ] Mock behavior is clearly identified as mock behavior.
- [ ] Provider availability is not inferred from registration alone.
- [ ] Tests cover timeout, failure, malformed response, and fallback cases.

## Memory and personalization

- [ ] Memory is scoped to the correct user and tenant.
- [ ] Retrieved memory is treated as data, not higher-priority instructions.
- [ ] Observations are separated from approved adaptations.
- [ ] No permanent preference or behavioral change is inferred from ambiguous signals.
- [ ] Sensitive data is not stored without a clear, justified requirement.
- [ ] Tests cover isolation and authorization.

## External tools and side effects

- [ ] Tool discovery is separate from permission to execute.
- [ ] The exact action and arguments are covered by authorization.
- [ ] Authorization and adapter bindings are revalidated before dispatch.
- [ ] Idempotency guarantees are documented and tested before relying on them.
- [ ] Uncertain outcomes are represented explicitly.
- [ ] No automatic retry occurs after an uncertain state-changing outcome.
- [ ] Reconciliation is explicit, authorized, and audited.
- [ ] Production dispatch remains disabled unless every required control is verified.

## AGLI and capability claims

- [ ] Metadata registration is not described as implemented language processing.
- [ ] Implemented, available, and verified states are kept distinct.
- [ ] Translation, speech, dialect, and language-detection claims have direct evidence.
- [ ] Benchmarks identify datasets, methods, and limitations.

## Tests and review

- [ ] Focused tests cover expected behavior.
- [ ] Failure and boundary cases are tested.
- [ ] Security and concurrency tests are added where relevant.
- [ ] Full relevant test suite is run.
- [ ] Optional-service skips are reported accurately.
- [ ] `python -m compileall backend tests scripts` is run when applicable.
- [ ] `pytest -q` is run when applicable.
- [ ] `python -m pip check` is run when applicable.
- [ ] `git diff --check` is run.
- [ ] The final diff contains only intended changes.
- [ ] Documentation matches the verified implementation.

## Final report

State clearly:

- What changed.
- What tests and checks were actually run.
- What passed, failed, or was skipped.
- What remains unverified.
- Any migration, configuration, deployment, or operational steps still required.
