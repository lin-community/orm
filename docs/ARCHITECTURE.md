# orm Architecture

`lin-community/orm` (`v0.1.9`, `Lin >= 0.22.0`, Apache-2.0, `[pure]`) is a compile-time, zero-reflection L2 ORM combining MyBatis-Plus style entity codegen (`std.gen`), `sqlc` SQL-First templates, fluent `QueryWrapper` builders, N+1-free batch eager preloading, and a transactional schema DDL migrator on top of `db` and `sql-builder`.

## 1. DAG Layering & Dependencies

External registry dependencies (strictly L1/L2 `[pure]`, zero FFI):
- `lin-community/db >=0.2.0` (unified `Database`, `ConnectionPool`, `Tx`, `DbValue`, `Row`, `DbDialect`)
- `lin-community/sql-builder >=0.1.0` (`Cond`, `BuiltSql`, `PlanUp`/`PlanDown` migration checksums)
- `lin-community/gen-kit >=0.1.0` (direct `gen_kit.*` code generation helpers for `std.gen`)

Internal acyclic module layout (`src/`):
1. **Errors, Budgets & Attributes**: `errors.lin` (`OrmErrorKind`, `OrmError`, `OrmLimits`, `CheckIdent`, `CheckSimpleIdent`, `CheckOptimisticLock`), `attrs.lin` (`@Table`, `@Id`, `@Column`, `@SoftDelete`, `@Version`), `page.lin` (`PageRequest`, `PageResult[T]`).
2. **Fluent Query Builder**: `wrapper.lin`, `wrapper_helpers.lin`, `wrapper_build.lin` (`QueryWrapper` with parameterized `sql_builder.Cond`, mandatory `WHERE` enforcement on writes, allowlist `OrderByAllowed`, soft-delete & multi-tenant scopes, optimistic lock updates, zero-alloc `*Into` builders).
3. **SQL-First (`sqlc`) Pipeline**: `sqlc_parser.lin`, `sqlc_compile.lin`, `sqlc_codegen.lin` (`-- name: <FnName> :one|:many|:exec` parser, `:paramName` -> `$1`/`?` dialect compiler respecting quotes/comments/`::` casts, typed Lin repository generator).
4. **Compile-Time Entity Codegen**: `codegen.lin`, `codegen_emit.lin` (`@file:When(BuildTarget.HAS_FS && BuildTarget.HAS_PROCESS)`, `GenerateOrmFromSnapshot` emitting `FromRow`, `Insert`, `SelectById`, `UpdateById`, `ExecUpdateById`, `DeleteById`, `SelectPage`).
5. **Runtime Sessions, Preloading & Migrations**: `session.lin` (`OrmSession`, `OrmTx`, `FromPool`, `PoolStats`, `WithTx` rollback guard), `batch.lin`, `preload.lin` (`PreloadHasMany`, `PreloadHasManyStr`, `PreloadBelongsTo`, `PreloadBelongsToStr`), `migrate.lin` (`SchemaMigrator`, `MigrateUp`, `RollbackSteps`).

## 2. Core Contracts & Invariants

- **Zero Runtime Reflection**: Entity schemas are declared via compile-time `@Attribute` annotations and expanded via `std.gen` snapshots.
- **No Unbounded Writes**: `BuildUpdate`, `BuildDelete`, and `BuildSoftDelete` fail closed with `OrmErrorKind.UnsafeQuery` if no `WHERE` predicate is present.
- **Strict Identifier & Sort Allowlists**: `OrderByAllowed` rejects any column outside the explicit allowlist or failing `[A-Za-z_][A-Za-z0-9_]*` (max 2 dot segments). Passing unvalidated `PageRequest.orderBy` directly to `Page` returns `OrmErrorKind.UnsafeQuery`.
- **Optimistic Locking**: `ExecUpdateById` / `CheckOptimisticLock` return `OrmErrorKind.OptimisticLockConflict` whenever `rowsAffected == 0`.
- **Zero-Alloc Hot Paths**: `BuildSelectInto`, `BuildCountInto`, `BuildUpdateInto`, `BuildDeleteInto`, and `CompileSqlQueryInto` reuse caller buffers (`0 B/op`, `0 allocs/op`).

## 3. Failure Degradation & Security Boundaries

- **SQL-Injection Defense**: Named `:param` lexing ignores colons inside single/double/backtick string literals, `--` line comments, nested `/* ... */` comments, and PostgreSQL `::` casts; unclosed quotes or comments fail with `OrmErrorKind.InvalidSqlTemplate`.
- **Pre-Allocation Budgets (`OrmLimits`)**: Bounds `maxSqlFileBytes`, `maxQueries`, `maxParams`, `maxPageSize`, `maxConditions`, `maxColumns`, and `maxEntities` fail closed with `OrmErrorKind.LimitExceeded`.
- **Transaction Rollback Preservation**: `OrmSession.WithTx` rolls back on `.Err` or panic while preserving exact `OrmErrorKind`.
- **S-Tier Security & Stress Verification**: Permanent `orm_s_security_test.lin` and `orm_security_torture_test.lin` suites plus a 62s 8-worker `--opt speed` stress run (`9.61M` ops, `3.43M/3.43M` injected faults recovered, `0` leaked pool connections, `68.84 MiB` peak RSS on `aarch64-macos`).

## 4. Explicit Non-Goals

- **Implicit Lazy-Loading Relation Graphs**: Intentionally excluded to prevent hidden N+1 queries; callers use explicit `PreloadHasMany` / `PreloadBelongsTo` or SQL-First `.sql` queries.
- **Concrete Driver Bundling**: `orm` depends only on `db` and never bundles MySQL, PostgreSQL, or SQLite FFI drivers directly.
- **Arbitrary Custom Field Types in `FromRow`**: Codegen currently maps `I64`, `I32`, `String`, `Bool`, `F64`, and `List[U8]`, emitting generator diagnostics for unsupported types.
