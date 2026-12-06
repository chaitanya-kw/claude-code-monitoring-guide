# Status and backlog

Recorded 2026-12-06 from Claude's session notes (last work: 2026-04-30). `HANDOVER.md` is older and lists Phase 0 steps that are done.

## Status

- **Phase 0** (local stack): done 2026-04-24. Prometheus 9090, Grafana 3000, OTel 4317/4318.
- **Phase 2** (identity and attribution): done 2026-04-27. The OTel transform promotes the `project` resource attribute (default `unknown`); Grafana anonymous auth and sign-up are off; per-repo attribution via `.envrc.example` and `docs/phase2-identity.md`.
- **Dashboards**: done 2026-04-28 against `docs/dashboard-spec.md` (the authoritative spec, reconciled with live metric names). Four dashboards in the Grafana "Claude Code" folder: `cc-per-developer`, `cc-team-lead`, `cc-eng-manager`, `cc-senior-management`, all on datasource uid `prometheus`.
- **Not started**: Phase 3 (GitHub poller) and Phase 1 (GCP VM + nginx + TLS).

## Deferred until after the 2026-04-30 demo

- **Loki stream labels**: promote `user_email` and `event_name` to stream labels. Add a `transform/promote_log_resource_attrs` processor to `otel-collector-config.yaml`, add it to the logs pipeline, restart the collector, and rewrite the Loki dashboard queries to stream-label syntax. This breaks queries over older data. Until then, filter with structured metadata (`| user_email="..."`), which works because `allow_structured_metadata: true` is set in `loki-config.yaml`.
- **Latency panels** (Tool Latency by Tool Name, API Response Latency; Loki timeseries grouped by `tool_name`, panel IDs 9 and 14 before removal): re-add once the metrics are confirmed to populate.
- **API Request Rate Over Time** (per-developer Loki `count_over_time` bars, panel ID 4 before removal): re-add only if the team wants it.
