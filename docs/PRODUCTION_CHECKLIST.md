# Production release checklist

## Platform foundation
- [ ] Choose and deploy the backend runtime and API domain
- [ ] Implement authentication, session expiry and account recovery
- [ ] Implement tenant isolation and role-based access control
- [ ] Add PostgreSQL migrations, backups and restore testing
- [ ] Add Redis-backed jobs and durable task state

## Agent execution
- [ ] Define versioned agent configuration schemas
- [ ] Implement orchestration and worker lifecycle
- [ ] Add run cancellation, idempotency and bounded retries
- [ ] Validate model output against typed schemas
- [ ] Add run-level trace IDs and audit events

## Integrations
- [ ] Store credentials in a server-side secret manager
- [ ] Implement OAuth state validation and token refresh
- [ ] Add provider adapters and real connection tests
- [ ] Enforce tenant, agent, user and capability permissions
- [ ] Verify webhook signatures and replay protection
- [ ] Add rate limits, timeouts and provider error mapping

## Governance and finance
- [ ] Persist approval requests and immutable decisions
- [ ] Require approval for external/high-impact actions
- [ ] Meter real tokens, requests, latency and provider charges
- [ ] Redact credentials and personal data from logs
- [ ] Add budgets, alerts and per-tenant usage limits

## Quality and operations
- [ ] Unit, integration and end-to-end test suites
- [ ] Accessibility and responsive-device testing
- [ ] Dependency pinning and vulnerability scanning
- [ ] CI build, tests and deployment gates
- [ ] Monitoring, alerting and incident runbooks
- [ ] Security review before production customer data
