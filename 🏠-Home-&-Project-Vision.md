## Overview

The Wind Power Prediction System is a production-ready MLOps platform designed to solve the "Intermittency Problem" in renewable energy. It transforms raw atmospheric sensor data into actionable power forecasts ($kW$) using physics-informed machine learning.

## The MLOps Lifecycle

This project implements the "Continuous Training & Monitoring" (CT/CM) pattern:

1. Orchestration: Apache Airflow manages the high-level DAG.
2. Versioning: DVC ensures data and pipeline reproducibility.
3. Governance: MLflow Registry manages model versions and deployment gates.
4. Serving: A hardened FastAPI + Nginx stack handles live traffic.
5. Observability: Evidently AI performs automated drift detection on production logs.