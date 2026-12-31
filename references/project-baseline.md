# AIBrain public project baseline

**Source:** https://github.com/Ahmadib12/AIBrain (public README)  
**Baseline reviewed:** 2026-12-31  
**Purpose:** Give the skill a conservative factual reference. Re-check the source README and code before relying on these details for a new task.

## Project description

AIBrain describes itself as a foundation for a universal, adaptive, multi-model AI assistant. The public README says the repository currently implements the backend and the initial Global Language Intelligence (AGLI) foundation.

## Runtime and setup documented by the source project

- Python 3.11 or newer.
- FastAPI application.
- Uvicorn development startup:

```bash
uvicorn backend.app.main:app --reload
```

- Swagger UI at `/docs`.
- OpenAPI document at `/openapi.json`.

## API routes documented by the source project

- `GET /health`
- `GET /api/v1/health`
- `GET /api/v1/agli/languages`
- `GET /api/v1/agli/languages/{code}`
- `GET /api/v1/providers`
- `GET /api/v1/providers/status`
- `POST /api/v1/providers/health/{provider_id}`
- `POST /api/v1/providers/chat`

Always inspect the current application routes before assuming this list is complete or unchanged.

## Foundations described as implemented

The public README describes the following foundations:

- FastAPI application entry point, environment configuration, structured JSON logging, standard error responses, and versioned API routing.
- Health endpoints.
- AGLI language and dialect metadata schemas, an in-memory language registry, language lookup and validation, and explicit capability status tracking.
- Provider-independent interfaces and schemas, an in-memory provider registry, priority-based model router, deterministic mock provider, bounded fallback/retry handling, and provider health monitoring.
- SQLite migrations and versioned persistence.
- PBKDF2 password storage and bearer sessions.
- Tenant-isolated personal-memory repositories and APIs.
- Explicit behavioral-learning observation and adaptation approval.
- Safe tool discovery and a read-only echo tool gateway.
- Local-provider and advanced-AGLI interfaces.
- Typed multimodal and stream-event contracts.
- SSE-style intelligence response endpoint.
- Bounded health-check timeout and per-provider health-check locking.
- External-tool safety contracts, guarded dispatcher foundations, evidence verification, trusted-runner attestation, and a bounded conformance runner.

This list is a summary of the public README, not an independent audit of every implementation.

## Important limitations explicitly stated by the source project

The public README lists these limitations:

- No real external AI provider integration.
- No real provider API credentials or paid-service calls.
- No language-detection model.
- No speech recognition or synthesis.
- No live-call or mobile functionality.
- No production deployment configuration.
- No Android or desktop application project.
- No real local-model runtime.
- No real tool implementations with consequential side effects.
- No complete distributed synchronization system.

It also states that the guarded external-tool dispatcher is not wired into the application gateway or API routes, no real provider is registered for it, and the existing state-changing execution path remains disabled.

## Critical safety notes from the public README

- The tool-execution recovery worker marks stale attempts as `outcome_unknown`; it does not retry or redispatch.
- An uncertain external outcome must be reconciled explicitly.
- The conformance runner is a bounded POSIX subprocess supervisor, not a hostile-code sandbox.
- Production use of the runner requires a separately hardened ephemeral VM/container and externally enforced network and resource controls.
- A signature proves possession of a registered key; it does not prove that a sandbox was genuine or uncompromised.
- The evidence verifier's hash checks establish byte integrity, not producer authentication on their own.
- Trusted-runner attestation and separate operator approval are part of the certification trust boundary.
- Production external dispatch remains disabled.

## How to use this baseline

Before making a claim about current functionality:

1. Check the current source code and tests.
2. Check current configuration and runtime wiring.
3. Confirm whether the feature is reachable through the application.
4. Confirm the relevant authorization and tenant boundaries.
5. Run the relevant tests.
6. State any remaining deployment or operational requirements.

If the code and this document differ, current verified code and tests take priority. Update this reference when the public project documentation materially changes.
