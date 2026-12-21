# 9. Architecture Decisions

Architecture decisions are recorded as ADRs (Architecture Decision Records) in [`adr/`](adr/).

Each ADR captures: context (why a decision was needed), the decision taken, and its consequences.

## ADR Index

| ADR | Title | Status |
|-----|-------|--------|
| [ADR-001](adr/ADR-001_stateless-request-scoped-analysis.md) | Stateless, request-scoped analysis | Superseded by ADR-009 |
| [ADR-002](adr/ADR-002_single-binary-embedded-assets.md) | Single binary with embedded static assets | Accepted |
| [ADR-003](adr/ADR-003_vanilla-js-no-framework.md) | Vanilla JS frontend — no framework | Accepted |
| [ADR-004](adr/ADR-004_go-standard-library-only.md) | Go standard library only — no external modules | Accepted |
| [ADR-005](adr/ADR-005_ip-anonymization-by-default.md) | IP anonymization unconditionally applied | Accepted |
| [ADR-006](adr/ADR-006_optional-geoip-graceful-degradation.md) | GeoIP as optional feature with graceful degradation | Accepted |
| [ADR-007](adr/ADR-007_canvas-2d-for-charts.md) | Canvas 2D API for bar charts — no charting library | Accepted |
| [ADR-008](adr/ADR-008_single-pass-streaming-analysis.md) | Single-pass streaming log analysis | Accepted |
| [ADR-009](adr/ADR-009_backend-filter-then-aggregate.md) | Backend filter-then-aggregate with temp file storage | Accepted, amended by ADR-010 |
| [ADR-010](adr/ADR-010_upload-ttl-cleanup.md) | Delete idle uploads after a TTL | Accepted |
| [ADR-011](adr/ADR-011_scheduled-vulnerability-scan.md) | Scan the latest release for vulnerabilities every day | Accepted |
