# Go Backend (planned)

Go REST API is the sole owner of USB Serial communication and PostgreSQL persistence. It validates protocol v1 messages, manages experiment lifecycle, preserves raw measurements, and calls Python Analysis over HTTP. See [architecture](../docs/architecture/overview.md), [protocol](../docs/protocol/serial-v1.md), and [database constraints](../docs/database/overview.md).
