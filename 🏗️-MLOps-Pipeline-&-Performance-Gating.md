## Reproducible Pipelines (DVC)

Every step from ingestion to training is defined in dvc.yaml. This ensures:

* Caching: If the data hasn't changed, DVC skips the expensive extraction steps.
* Traceability: Every model artifact is linked to the exact version of the code and data that created it.

## The Enterprise Quality Gate
We implemented an automated Promotion Logic in train_model.py. A model is only eligible for the @champion alias if it meets these criteria:

* $R^2$ Score $\geq 0.85$ (Statistical accuracy)
* SMAPE $\leq 20\%$ (Percentage error stability)
* Feature Parity: Must match the schema defined in feature_spec.yaml.

## Registry Management
We use DagHub/MLflow as our Source of Truth. This decouples the training environment from the serving environment. The API does not load "files"; it requests the latest model tagged with the @champion alias.