# orm Roadmap

Tracks the planned evolution of `lin-community/orm` (currently `v0.1.9`, `Lin >= 0.22.0`).

## Stage 1 — Current Baseline (`v0.1.x`, S-Core Completed)

- Compile-time entity annotations (`@Table`, `@Id`, `@Column`, `@SoftDelete`, `@Version`) + `GenerateOrmFromSnapshot` codegen.
- Fluent `QueryWrapper` with zero-alloc `*Into` builders, strict allowlist `OrderByAllowed`, soft-delete, tenant scoping, and optimistic locking.
- SQL-First `sqlc` template parser/compiler/codegen, `db.ConnectionPool`-backed `OrmSession` / `OrmTx`, N+1-free `PreloadHasMany` / `PreloadBelongsTo`, and checksum-verified `SchemaMigrator`.
- S-tier security & 62s multi-worker `--opt speed` stress verification (`9.61M` ops, `100%` fault recovery on `aarch64-macos`).

## Stage 2 — Richer Type Mapping & Bulk Operations (`v0.2.x`)

- **Extended `FromRow` Type Support**: Add `Option[T]` nullable column decoding, `decimal.Decimal` exact financial fields, and ISO-8601/epoch timestamp helpers in `codegen_emit.lin`.
- **Upsert & Returning Support**: Dialect-aware `ON CONFLICT ... DO UPDATE` (PostgreSQL/SQLite) and `ON DUPLICATE KEY UPDATE` (MySQL) helpers in `QueryWrapper` and `batch.lin` (prerequisite: `sql-builder` upsert clause support).
- **Many-to-Many Batch Preloading**: Explicit join-table batch loader preserving `maxParams` chunking.

## Stage 3 — Long-Run Linux Soak & Live Driver Matrix (`v0.3.x`)

- **24-Hour `x86_64-linux` Soak**: Execute sustained multi-worker pool + migration + optimistic-lock contention soak on Linux CI runners against live PostgreSQL and MySQL instances (currently validated locally on `aarch64-macos` with `MockDriver`).
- **Schema Drift Inspection**: Read-only schema diff warnings in `SchemaMigrator` comparing expected entity annotations against applied migration metadata.

## Quality Tier Exit Criteria (Honest Status)

| Tier | Criteria | Current Status |
| :--- | :--- | :--- |
| **A** | `fmt`/`check`/`test` (def/opt/`--race`), zero FFI, `<=600L` modules, `0` breaking semver, `Lin 0.22.0` benchmarks | **Met (`0.1.9`)** |
| **S (macOS local)** | Permanent S-tier security/fault regression suite + 62s 8-worker `--opt speed` stress report (`9.61M` ops, `0` leaks, `0` unexpected errors) | **Met (`0.1.9`)** |
| **S+ (24h Linux live DB)** | 24h `x86_64-linux` soak against live PostgreSQL/MySQL servers | **Planned (Stage 3)** |
