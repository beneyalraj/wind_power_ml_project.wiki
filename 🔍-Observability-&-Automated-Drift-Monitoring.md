## The "Silent Failure" Problem
ML models don't "crash" like traditional code; they simply start giving wrong answers as world distributions shift (Data Drift).

## Statistical Methodology
We implement Kolmogorov-Smirnov (K-S) Tests via Evidently AI.

* Why K-S? It is a non-parametric test that compares the cumulative distribution functions (CDFs) of two samples. It is ideal for continuous variables like wind speed.
* The Baseline: We use reference_data.csv (a snapshot of the training distribution) as the "Ground Truth."

## Automation via Sidecar Container
The monitoring is decoupled. A Linux cron job triggers the Dockerfile.monitor container weekly. It:

* Mounts the logs/ volume.
* Analyzes the last 7 days of JSONL production logs.
* Compares them against the reference baseline.
* Overwrites the drift_report.html file, which Nginx serves instantly.

## The Retraining Trigger
If drift is detected in $>50\%$ of features, it signals the need for a Retraining Cycle. The team is alerted to trigger the Airflow DAG with the latest "drifted" data included in the new training set.