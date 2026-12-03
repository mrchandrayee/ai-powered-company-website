# Implementation status and production boundary

## What this repository currently is

The deployed application is a React + Vite static demo hosted on GitHub Pages. Agent catalogue data, task activity, approvals, integration settings, provider health and cost charts are demo data or browser-local component state. The frontend does not authenticate users, persist tenant data, execute agents, call provider APIs, or enforce server-side permissions.

The UI must not represent simulated activity as live execution. The dashboard status labels have been updated to explicitly say DEMO MODE and sample counts are identified as demo values.

## Completed hardening in this change

- Fixed the missing `Plug` icon import used by the Integrations navigation.
- Added cleanup for the toast timeout when a new toast replaces an old one and when the app unmounts.
- Replaced the misleading orchestrator-live status with an explicit demo status.
- Removed the fabricated offset from the active-run metric and made the review count respond to local demo approvals.
- Added page description and Open Graph metadata.

## Work required before production

These are not honestly deliverable as live features from a static GitHub Pages repository alone:

1. **Identity and tenant security:** backend authentication, session management, tenant isolation, RBAC and server-side authorization.
2. **Persistent data:** PostgreSQL schema, migrations, backups, tenant-scoped records and retention policies.
3. **Agent runtime:** a server-side orchestration worker, queue, run state machine, idempotency, cancellation, bounded retries and durable execution history.
4. **Provider connections:** backend adapters, OAuth/token refresh, encrypted secret storage, webhook verification and provider-specific scopes.
5. **Tool permissions:** deny-by-default agent capability grants enforced on every server request.
6. **Approvals:** durable approval requests with actor, payload hash, expiry, decision and replay protection.
7. **Observability:** structured redacted logs, traces, usage metering, real cost attribution and alerts.
8. **Operations:** deployment secrets, domain/CORS configuration, migrations, monitoring, incident response and security review.

## Required deployment configuration

GitHub Pages only serves static assets. A production backend must be deployed separately to a server/container platform with a managed database, Redis/queue and secret manager. Configure the frontend API base URL only after that backend is deployed and protected. Never put provider API keys, database credentials, JWT signing keys or encryption keys in Vite `VITE_*` variables.

## Release gate

Do not advertise this repository as a production autonomous-agent platform until the backend controls above are implemented and independently tested. The GitHub Pages build succeeding verifies static asset compilation/deployment only; it does not verify provider connectivity or agent execution.
