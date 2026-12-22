# Incident Triage Assistant — engineering design

![Reference architecture](engineering-architecture.svg)

## Design and scope

The local browser submits a synthetic incident to a Python API, which retrieves relevant runbook evidence.

## Security boundaries

Deterministic evidence and optional model text are separate; a human records a single review decision.

The local SQLite store is not a production tamper-proof audit system; never expose the unauthenticated app or ingest customer logs.

## Verification and failure behavior

Tests verify retrieval, abstention, review behavior, input validation and mocked model data handling.

Review the README and CI results for reproducible commands. Do not present a passing static or mock test as evidence of production deployment or live control effectiveness.

## Production evolution

Add identity-aware access, retention, tenant boundaries, approved telemetry and customer acceptance testing.
