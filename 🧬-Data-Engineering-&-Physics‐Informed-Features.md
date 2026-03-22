## Data Lineage

The pipeline ingests raw HDF5 files from NREL S3 buckets. We utilize a "Medallion-style" data architecture:

* Raw: Immutable HDF5 files.
* Interim: Partitioned Parquet files (extracted by layout_id for horizontal scalability).
* Processed: Scaled, validated, and feature-engineered tensors ready for training.

## Physics-Informed Feature Engineering

To improve model generalization, we don't rely solely on raw inputs. We engineered features based on the laws of aerodynamics:

* The Power Law ($v^3$): Kinetic energy in wind is proportional to the cube of its speed. We engineered wind_speed_cubed to capture this non-linear relationship.
* Cyclical Encoding: Wind direction (^\circ-359^\circ$) is transformed into sin and cos components. This prevents the "Cliff Error" where the model treats 59^\circ$ and ^\circ$ as opposites rather than neighbors.
* Wake Effect Proxy: Turbulence Intensity ($TI$) is used to adjust effective wind speed ($v \times (1-TI)$), simulating the energy loss in trailing turbines.

## Data Contracts (Pandera)

We utilize Pandera to enforce strict schemas at every stage. If a sensor sends a negative wind speed or a malformed turbine count, the pipeline fails immediately, preventing "Garbage In, Garbage Out."