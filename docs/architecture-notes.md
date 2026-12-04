# Istio and Telemetry Architecture Notes

## Objective

Define the scope and technical architecture for detecting application and infrastructure anomalies in an Istio service mesh.

## Request Telemetry

Each pod runs an Istio sidecar proxy based on Envoy. Envoy intercepts inbound and outbound service traffic and records dimensions such as source and destination workload, protocol, response code, and request duration.

The Prometheus Istio integration exposes metrics including:

- `istio_requests_total`: cumulative count of requests, labeled by source/destination workload and service, response code, and other dimensions.
- `istio_request_duration_milliseconds`: histogram of request latency in milliseconds.
- `istio_request_bytes` and `istio_response_bytes`: request and response byte distributions.

Prometheus scrapes the Istio control plane and proxies through the configured Kubernetes service-discovery and telemetry endpoints. The feature pipeline queries these metrics using Prometheus APIs or remote storage.

## Traffic Metric Flow

1. The load generator sends traffic to the sample application through Istio ingress.
2. Envoy sidecars record request count, status code, and duration telemetry.
3. Prometheus scrapes and stores Istio metrics.
4. The feature pipeline aggregates metrics into fixed time windows.
5. The anomaly detector compares current feature vectors with baseline behavior.
6. The dashboard displays metrics and anomaly scores; alerts are emitted for anomalous periods.

## Architecture

```mermaid
flowchart LR
    LB[Load Generator] --> IG[Istio Ingress Gateway]
    IG --> VS[Istio VirtualService]
    VS --> AP[Sample App]
    AP --- EP[Envoy Sidecar]
    IG --- IGEP[Envoy Sidecar]
    EP -->|Istio telemetry| PR[Prometheus]
    IGEP -->|Istio telemetry| PR
    PR --> FP[Feature Pipeline]
    FP --> AD[Anomaly Detector]
    AD --> DB[Streamlit or Grafana]
    AD --> AL[Alerts]
```

The cluster is intended to run locally in `kind`, with all components deployed inside or near a dedicated Kubernetes namespace.

## Fault Scenarios

| Scenario | Injection Mechanism | Observable Signals |
|---|---|---|
| Latency spike | Istio VirtualService fault delay | Increased request duration p50/p95/p99 |
| 5xx burst | Istio VirtualService fault abort | Increased 5xx ratio |
| Traffic surge | High-rate load generator | Increased request throughput |
| CPU spike | CPU stress workload or application load | Increased CPU use and reduced capacity |
| Memory spike | Memory stress workload or allocation path | Increased memory use, potential restarts |

## Feature Pipeline

Candidate features include:

- Request rate
- 5xx request ratio
- p50, p95, and p99 latency
- CPU utilization
- Memory utilization
- Pod restart count
- Time-window trend and rolling-baseline deltas

Prometheus label cardinality must remain controlled. Service and workload labels should be fixed and useful for grouping; avoid emitting unbounded labels.

## Anomaly Detection

Initial approaches:

- Rule and rolling-baseline baselines for low-complexity validation
- Isolation Forest or robust z-score models as the first ML baseline
- Optional PyTorch autoencoder for a later nonlinear comparison

A window label is anomalous if a known injected fault overlaps the window. Offline evaluation will use recorded traffic and resource metrics.

## Evaluation

Primary metrics:

- Precision = correctly detected anomaly windows / all detected anomaly windows
- Recall = correctly detected anomaly windows / all anomalous windows
- F1-score = harmonic mean of precision and recall
- Time-to-detect = seconds between fault start and first alert

Each experiment should report model, feature set, window size, threshold, fault type, duration, and random seed.

## Scope and Assumptions

- Local development targets a single-node or multi-node kind cluster.
- Istio and Prometheus configuration are preproduction and intended for controlled experiments.
- CPU and memory faults are isolated from latency and 5xx fault windows.
- Dashboards support manual investigation and alerts; paging integrations are optional.

## Implementation Sequence

1. Build kind cluster and install Istio and Prometheus.
2. Deploy sample application and ingress route.
3. Add load generation and fault injection.
4. Create metric aggregation and baseline features.
5. Train and evaluate anomaly detectors.
6. Build Grafana or Streamlit views.
7. Automate reproducible test scenarios and report generation.
