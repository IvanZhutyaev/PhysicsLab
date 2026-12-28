# Python Analysis (planned)

Separate Python 3 service (FastAPI, NumPy, SciPy) for validated time-series analysis. It receives source measurements and experiment parameters from Go; it does not connect directly to PostgreSQL. Synthetic series are test fixtures only and must never be presented as physical results. See [architecture](../docs/architecture/overview.md) and [experiment method](../docs/experiments/free-oscillations.md).
