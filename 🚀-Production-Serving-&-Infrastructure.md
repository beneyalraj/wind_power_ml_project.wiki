## Architecture Decoupling
The serving stack uses Docker Compose to run four isolated microservices:

* Nginx: Reverse proxy handling path-based routing.
* FastAPI: The high-performance inference engine.
* Streamlit: The interactive stakeholder dashboard.
* Monitor: The sidecar observability container.

## Zero-Latency Telemetry
A major engineering highlight is our Asynchronous Logging strategy. To prevent disk I/O from slowing down predictions:

* Request hits /predict.
* Model generates inference.
* FastAPI returns JSON to user immediately.
* BackgroundTask silently appends the transaction to predictions.jsonl.

## Nginx Routing Table
| Route | Service | Usage |
| :--- | :--- | :--- |
| / | Streamlit | Human-in-the-loop dashboard |
| /api | FastAPI | Programmatic B2B inference |
| /report | Static HTML | Observability/Drift dashboard |