# PostgreSQL data model direction

Initial MVP entities and fields are specified in [architecture overview](../architecture/overview.md) and the MVP requirements. Schema implementation is intentionally deferred until the Backend step; this document records constraints to carry into migrations:

- UUID primary keys for experiments/configuration/device/sensor/analysis; measurement may use BIGINT or UUID, chosen before the first migration.
- Foreign keys from configurations, measurements, analyses, sensors/devices, and reports to their owners.
- Unique measurement identity within an experiment and sensor stream: `(experiment_id, sensor_id, sequence_number)`.
- Index foreign-key lookup fields and device timestamp/received time for time-series queries.
- Preserve raw JSON payload and raw distance/validity; analysis never overwrites source measurements.
- `mass_g`, `spring_constant_n_m`, and `initial_displacement_mm` remain nullable when unknown.
- Persist analysis algorithm version, quality metadata and status/error; do not persist fabricated numeric values on failure.
- Use transactions for related experiment/configuration changes and measurement batches as appropriate.

Exact SQL types, check constraints, cascade/deletion policy and indexes must be settled with the first migration and tests, before the Backend is used for real experiment data.
