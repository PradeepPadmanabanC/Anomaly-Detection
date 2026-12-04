# Istio Traffic Anomaly Detection

A local, end-to-end project for detecting application and infrastructure anomalies in an Istio service mesh running on Kubernetes.

## Project Goal

Build a reproducible environment that generates traffic, injects faults, collects telemetry, extracts features, detects anomalies, and displays results with evaluation metrics.

## Architecture

```mermaid
flowchart LR
    LC[Load Generator] --> IW[Istio Ingress / VirtualService]
    IW --> APP[Sample Application]
    APP --> ENV[Envoy Sidecar]
    IW --> ENVGW[Envoy Ingress Gateway]
    ENV --> PROM[Prometheus]
    ENVGW --> PROM
    PROM --> PIPE[Feature Pipeline]
    PIPE --> ML[Anomaly Detector]
    ML --> DASH[Streamlit or Grafana]
    ML --> ALERT[Alerts]
```

The detailed design and telemetry notes are available in [docs/architecture-notes.md](docs/architecture-notes.md).

## Fault Scenarios

| Scenario | Injection Method | Telemetry / Resource Signal |
|---|---|---|
| Latency spikes | Istio VirtualService delay injection | Increased request-duration percentiles |
| 5xx error bursts | Istio VirtualService HTTP abort injection | Increased 5xx response ratio |
| Traffic surges | Load-generator spike | Increased request throughput |
| CPU spikes | CPU stress workload | Increased pod CPU utilization |
| Memory spikes | Memory stress workload | Increased pod memory utilization |

## Technology Stack

- **Local Kubernetes:** kind
- **Service mesh:** Istio
- **Proxy and telemetry:** Envoy
- **Metrics:** Prometheus
- **Visualization:** Grafana or Streamlit
- **Feature and ML pipelines:** Python, pandas, scikit-learn
- **Optional deep-learning baseline:** PyTorch
- **Load generation:** k6 or Locust

## Repository Layout

```text
.
├── infrastructure/    # kind, Istio, Prometheus, and dashboard configuration
├── apps/              # Sample application and load generator
├── pipeline/          # Metric collection and feature engineering
├── models/            # Training and anomaly-inference code
├── dashboards/        # Grafana dashboards or Streamlit application
├── tests/             # Fault-scenario and model evaluation tests
├── docs/              # Architecture and technical documentation
└── README.md
```

## Key Metrics

- **Precision** — proportion of detected anomaly windows that are real
- **Recall** — proportion of real anomaly windows detected
- **F1-score** — balance between precision and recall
- **Time-to-detect** — seconds between fault start and the first alert

## Istio Telemetry

Istio sidecars expose traffic telemetry through Envoy. Prometheus collects metrics such as:

- `istio_requests_total` — cumulative request counts
- `istio_request_duration_milliseconds` — request-duration histogram
- `istio_request_bytes` — request-size metrics
- `istio_response_bytes` — response-size metrics

## Planning Status

- [x] Define project objective and scope
- [x] Define architecture and telemetry flow
- [x] Define five fault scenarios
- [x] Lock in the initial technology stack
- [x] Define evaluation metrics
- [ ] Implement local Kubernetes infrastructure
- [ ] Deploy Istio and Prometheus
- [ ] Build the feature pipeline
- [ ] Train and evaluate anomaly detectors
- [ ] Add dashboards and alerts

## Definition of Done

The initial repository documentation is complete when:

- This README outlines the project, architecture, scenarios, stack, and evaluation criteria.
- `docs/architecture-notes.md` documents Istio telemetry and the end-to-end component flow.
- Subsequent implementation work can be traced to the planned repository structure.
