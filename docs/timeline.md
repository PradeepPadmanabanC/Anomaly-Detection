## Project Roadmap & Timeline

This project follows a 4-week build plan from local service mesh setup to real-time anomaly detection and visualization:

| Phase | Target Dates | Focus & Key Tasks | Deliverable | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Phase 1: Planning & Local Mesh Lab** | Dec 5 – Dec 11, 2026 | Finalize architecture notes, spin up local `kind` K8s cluster, install Istio, and deploy `bookinfo` + Prometheus/Grafana add-ons | `docs/architecture-notes.md` & `infra/setup-mesh.sh` | 🟡 In Progress |
| **Phase 2: Traffic & Fault Simulation** | Dec 12 – Dec 18, 2026 | Build Python load simulator, create Istio `VirtualService` fault rules (`delay` & `abort`), and export labeled Prometheus metrics | `traffic-gen/`, `infra/faults/` & dataset | ⬜ Planned |
| **Phase 3: Feature Engineering & ML** | Dec 19 – Dec 25, 2026 | Engineer rolling RPS/latency/error features, implement statistical baseline (MAD/Z-score), and benchmark Isolation Forest | `pipeline/` & `notebooks/evaluation.ipynb` | ⬜ Planned |
| **Phase 4: Real-Time Detector & UI** | Dec 26 – Jan 1, 2027 | Build live polling detector, integrate Grafana annotations / Streamlit dashboard, and add demo recording | `detector.py`, dashboard & final docs | ⬜ Planned |

### Milestone Checklist
- [ ] **Week 1:** Local Kubernetes cluster running Istio with live `istio_requests_total` metrics scraped by Prometheus
- [ ] **Week 2:** Automated traffic generator + Istio fault injection scripts logging ground-truth anomaly windows
- [ ] **Week 3:** Feature pipeline and comparative evaluation (Statistical Baseline vs. Isolation Forest)
- [ ] **Week 4:** Real-time anomaly detector with live dashboard alerts and end-to-end reproduction guide