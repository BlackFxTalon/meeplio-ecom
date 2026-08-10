# Use Sentry with bounded local structured observability

Meeplio Store uses Sentry Cloud for web/API error monitoring, sampled tracing, releases, private source maps, uptime, alerts, and scheduled-job check-ins, while Nginx, Next.js, and NestJS retain bounded structured local logs. A shared vendor-neutral observability package defines the versioned event envelope, safe-field allowlists, redaction, and test transports; Sentry and Pino adapters remain application-owned.

## Considered options

- Self-hosted Loki, ELK, Prometheus, Grafana, or an OpenTelemetry collector were rejected because their memory and operational cost are disproportionate on the shared 2 GB VDS.
- Shipping every log to a hosted service was rejected to limit cost, egress, data exposure, and alert noise; only errors, selected security/operational events, job check-ins, and sampled traces leave the host.
- Session Replay, profiling, raw request/response capture, and product analytics were rejected because the portfolio MVP does not justify their privacy and quota cost.
- Treating Sentry as an audit store was rejected because administrative and security state changes require the canonical append-only PostgreSQL Audit Log.
- Automatic restarts, rollback, or database restore from the watchdog were rejected; monitoring reports transitions and runbooks guide explicit recovery.

## Consequences

Every public request receives an edge-generated 128-bit correlation ID propagated through logs, Problem Details, and Sentry tags while Sentry keeps its own trace/span context. Logging uses a stable JSON event catalog and strict pre-emission allowlists that exclude bodies, credentials, contact data, raw IPs, query values, uploaded names, and SQL parameters. Telemetry fails open during Sentry outages, local rotation bounds disk use, a non-resident host watchdog reports resource/TLS/backup state transitions, and health, uptime, cron, source-map, redaction, alert, and runbook behavior become production acceptance gates. The team accepts limited centralized log search in exchange for fitting the shared-host resource and cost budget.
