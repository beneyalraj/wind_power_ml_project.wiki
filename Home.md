## Step-by-Step System Flow

* Environment Configuration: Clone the repository and create a .env file from the .env.example template. Populate it with your AWS S3 credentials, DagsHub tokens, and MLflow tracking URI.
* Dependency Installation: Initialize a Python 3.10 virtual environment and run pip install -r requirements.txt -r requirements-dev.txt to install the full stack, including Pandera, DVC, and FastAPI.
* Remote Data Ingestion: Execute python src/ingestion/load_data.py. This script authenticates with the NREL S3 bucket and streams the raw wind_plant_data.h5 (HDF5) file into the data/raw/ directory.
* Raw Schema Validation: Run python src/data/validate/validate_raw.py. This uses Pandera to verify the HDF5 metadata, ensuring all required sensors are present and values fall within physical bounds (e.g., no negative wind speeds).
* High-Performance Extraction: Execute python src/data/extract/extract_to_parquet.py. This deconstructs the monolithic HDF5 file into a Partitioned Parquet structure in data/interim/, organized by layout_id for optimized disk I/O.
* Physics-Informed Feature Engineering: Run python src/features/build_features.py. This applies domain-specific transformations, including $v^3$ (Wind Power Law), cyclical sin/cos wind direction encoding, and turbulence-adjusted effective wind speed.
* Version-Controlled Data Splitting: Run python src/dataset/split_dataset.py. This divides the data into train, val, and test subsets in data/processed/ and generates a dvc.lock file to ensure the exact data state is reproducible.
* Feature Contract Validation: Execute python src/validation/validate_features.py. This final check ensures the engineered features match the production schema defined in configs/feature_spec.yaml before hitting the model.
* Experiment Tracking & Training: Run python src/training/train_model.py. This initializes MLflow to track hyperparameters (n_estimators, learning_rate) and logs performance metrics for multiple Gradient Boosting iterations to DagHub.
* Performance Gating: During training, the script evaluates the model against an Enterprise Gate. If the $R^2$ score is below 0.85, the script executes a sys.exit(1), blocking the model from being saved or registered.
* Model Registration: If the gate is passed, the model is pushed to the MLflow Model Registry and assigned the @champion alias, decoupling the training artifact from the serving code.
* Remote Artifact Sync: Run dvc push to upload the heavy .joblib model binaries and Parquet data versions to the remote DVC storage (S3 or DagHub).
* Infrastructure Provisioning: Provision an AWS EC2 instance (t3.micro or larger) and install Docker and Docker Compose.
* Containerized Stack Deployment: Run docker-compose up -d --build on the EC2 instance. This launches four isolated containers: Nginx, FastAPI, Streamlit, and the Monitor.
* Production Model Pull: On startup, the FastAPI container utilizes a lifespan event to query the MLflow Registry and download the latest @champion model directly into memory.
* Reverse Proxy Configuration: Nginx begins listening on Port 80, performing path-based routing: /api requests go to FastAPI, root / goes to Streamlit, and /report serves the monitoring dashboard.
* Asynchronous Telemetry Logging: As users hit the /predict endpoint, FastAPI utilizes BackgroundTasks to asynchronously append inputs and predictions to logs/predictions.jsonl via a shared Docker Volume.
* Scheduled Monitoring Automation: Configure a Linux Cron job on the EC2 instance to trigger the monitor container on a weekly schedule (e.g., 0 2 * * 1 docker compose run monitor).
* Statistical Drift Detection: The monitor.py script executes Kolmogorov-Smirnov (K-S) tests via Evidently AI, comparing the last 7 days of production logs against the reference_data.csv training baseline.
* Observability Dashboard Update: The monitor overwrites the drift_report.html file in the shared volume. Nginx instantly serves this updated report at http://<EC2-IP>/report for real-time stakeholder observability.