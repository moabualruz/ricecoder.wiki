# RiceGrep Operations & Observability

This page documents the production-grade operations surface that RiceGrep delivers as part of the Ultrafast Hybrid Search stack. The implementation closely follows the milestone requirements for v1.2 operations and observability (requirements M3-1.1 through M3-1.12 and feature specs F-3.1.*–F-3.3.*). You will also find traceability notes back to the supporting designs (`monitoring-metrics-and-alerting`, `performance-benchmarking-and-tuning`, and `admin-tools-and-reindexing`).

## Observability Pipeline

1. **Telemetry & Prometheus metrics**
   - `VectorTelemetry` and `VectorMetrics` register counters, histograms, and gauges under the `ricegrep_vector_*` namespace in `projects/ricecoder/crates/ricegrep/src/vector/observability.rs`.
   - Every embedding batch, Qdrant call, cache hit/miss, and error pushes aggregation data into this registry plus the `VectorTelemetrySnapshot` snapshot. Resource usage is sampled via `SystemResourceSampler` (sysinfo-driven) and reflected through gauges.
   - `/metrics` (see `projects/ricecoder/crates/ricegrep/src/api/http.rs`) refreshes the sampler, records the latest snapshot via `MetricsStorage`, and serves the scraped Prometheus payload.
2. **History & retention**
   - `MetricsStorage` stores each telemetry snapshot, prunes entries older than 90 days, and can aggregate data into configurable buckets (`minutes` and `bucket_minutes`) before `/metrics/history` returns the result.
   - The retention logic satisfies requirements F-3.2.11, F-3.2.18–F-3.2.20 and keeps dashboards/analytics honest.
3. **Grafana dashboards**
   - Prebuilt dashboard templates live under `projects/ricecoder/crates/ricegrep/dashboards/`. They map to the same metrics exported by `VectorMetrics` and include panels for latency, resource utilization, alert states, and benchmark trends.

## Alerting & Notification

- `AlertManager` (see `projects/ricecoder/crates/ricegrep/src/vector/alerting.rs`) consumes telemetry snapshots, evaluates `AlertRule` definitions, and transitions alerts through the `Inactive → Pending → Firing → Resolved` lifecycle.
- Alerts carry severity metadata, last observed values, thresholds, acknowledgement/resolve timestamps, and optional actor+note text, satisfying the requirement for structured alert summaries (F-3.2.5–F-3.2.17).
- `/alerts`, `/alerts/{name}/ack`, `/alerts/{name}/resolve`, and `/health` expose the current status, allow manual acknowledgements/resolutions, and surface `AlertSummary` (which includes actor/note/resolve data). These endpoints exist in `projects/ricecoder/crates/ricegrep/src/api/http.rs` and keep the API gateway alerted to system health.
- When alerts fire, `Notifier` implementations log to email/slack/pagerduty-style sinks, and `CircuitBreakerRemediator`/`RestartRemediator` log remediation activity per the automated recovery guidance (M3-1.4–M3-1.9).

## Administration & Reindexing

- The `/admin/command` POST endpoint routes `AdminAction` requests to `AdminToolset` (`projects/ricecoder/crates/ricegrep/src/admin.rs`), which orchestrates chunking (`ChunkProducerBuilder`), BM25 ingestion (`Bm25IndexBuilder`), telemetry hooking, and configuration overrides.
- Actions cover `Reindex`, `Optimize`, `ClearCache`, and `UpdateConfig` with human-readable `AdminCommandResponse` payloads. Each command updates global telemetry (via `VectorTelemetry`) so the observability pipeline shows ingestion progress and index stats.
- Commands are idempotent where possible, obey zero-downtime practices, and mention the `LexicalIngestStats` summary so admin dashboards can ingest the results.

## Benchmarking & Regression Detection

- `BenchmarkHarness` (`projects/ricecoder/crates/ricegrep/src/performance.rs`) executes BM25, ANN, hybrid, and fallback runs and captures `BenchmarkResult` data points (latency histograms, recall metrics, throughput, etc.).
- `BenchmarkCoordinator` persists each run to `BenchmarkStorage` (`projects/ricecoder/crates/ricegrep/src/benchmarking.rs`), updates baselines, and feeds `RegressionDetector` alerts that compare the latest hybrid/fallback delta versus the BM25 baseline (F-3.1.2, F-3.1.5, F-3.1.17).
- `/benchmarks/run` handles both suite runs (with regression alerting) and individual mode requests; the CLI entrypoint bin `ricegrep_bench` and helper scripts (`run_performance_benchmarks.*`) reuse the same coordinator so CI/CD gates can trigger the same logic.
- Load testing occurs through `BenchmarkCoordinator::run_load_test`, collecting worker-level latency/QPS data and CPU/memory snapshots before persisting `LoadTestRecord` artifacts.
- Benchmark regressions trigger the same alerting stack so the monitoring dashboards reflect quality deltas (M3-1.6, M3-1.9).

## Consumption & Dashboards

- `/metrics`, `/alerts`, and `/health` integrate with Prometheus/Grafana, Alertmanager, and downstream dashboards.
- The `RiceGrep-Operations.md` wiki page (this file) plus `RiceGrep.md` direct operators to the endpoints, code references, and spec traceability, satisfying the trace requirement for documentation updates (SSD phase: Trace Update).
- For automation scripts, refer to `projects/ricecoder/crates/ricegrep/dashboards/` and the `/benchmarks/run` endpoint to validate results before merge windows.

## Testing Observability & Operations

- `cargo test -p ricegrep vector::observability vector::alerting` ensures telemetry/alerting metrics are registered and increments counters/histograms as expected (per the context notes in `.kiro/specs/.../context/implementation-1.md` and `implementation-2.md`).
- `cargo test -p ricegrep performance` covers statistical detectors and load-test instrumentation.
- Operator-run smoke tests (curling `/metrics`, `/alerts`, `/admin/command`) verify that the API gateway wiring remains alive.

## References

- `.kiro/specs/ricecode-ricegrep-ultrafast-hybrid-search/milestones/v1.2-operations-and-observability/` for requirements, design, and rollup details.
- `projects/ricecoder/crates/ricegrep/src/api/http.rs`, `vector/observability.rs`, `vector/alerting.rs`, `admin.rs`, `benchmarking.rs`, and `performance.rs` for the implementation.
- Wiki pages `RiceGrep.md` and this page for user-facing guidance.
