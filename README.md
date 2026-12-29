# orm

English | [简体中文](README.zh-CN.md)

Pure-Lin compile-time, zero-reflection ORM combining **MyBatis-Plus entity codegen** (`std.gen`), **`sqlc` SQL-First templates**, and a fluent **`QueryWrapper`** backed by [`sql-builder`](https://github.com/lin-community/sql-builder) and [`db`](https://github.com/lin-community/db).

Built for [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`.

## Features

- **Custom entity annotations (`src/attrs.lin`)**: `@Table`, `@Id`, `@Column`, `@SoftDelete`, and `@Version` declared via `@Attribute` (zero runtime reflection).
- **Compile-time entity codegen (`GenerateOrmFromSnapshot`)**: reads a `std.gen.Snapshot` and emits typed column constants, `FromRow`, `Insert`, `SelectById`, `UpdateById` (with optimistic-lock `version = version + 1` and `WHERE version = current`), `ExecUpdateById` (`OptimisticLockConflict` on `rowsAffected == 0`), `DeleteById` (soft-delete `UPDATE` or hard `DELETE`), and `SelectPage`.
- **SQL-First `sqlc` mode (`ParseSqlQueries`, `CompileSqlQuery`, `GenerateSqlcModule`)**: parses `-- name: <FnName> :one|:many|:exec` blocks and rewrites `:paramName` into PostgreSQL `$1` (reusing indices for repeated params) or MySQL/SQLite `?` placeholders while strictly skipping single/double/backtick quotes, `--` line comments, nested `/* ... */` block comments, and PostgreSQL `::` casts.
- **Safe `QueryWrapper` & Pagination (`PageRequest`, `PageResult[T]`)**: parameterizes all predicates through `sql_builder.Cond`, forbids `UPDATE`/`DELETE`/soft-delete without `WHERE` (`OrmErrorKind.UnsafeQuery`), enforces explicit column allowlists via `OrderByAllowed`, and bounds `pageSize` via `OrmLimits`.
- **First-Class `db.ConnectionPool` Sessions (`OrmSession`, `OrmTx`)**: `OrmSession.FromPool` / `FromDatabase`, `PoolStats()` passthrough, `QueryWrapperRows` / `ExecUpdate` / `ExecDelete`, and `WithTx` rollback guard preserving exact `OrmErrorKind`.
- **N+1-Free Batch Eager Preloading (`PreloadHasMany`, `PreloadBelongsTo`)**: Deduplicates keys and executes a single parameterized `IN (...)` batch query via `sql_builder` for `I64` and `String` foreign keys with strict identifier & `maxParams` guards.
- **L2 Schema DDL Migrator (`SchemaMigrator`)**: Checksum-verified (`sql_builder.PlanUp`/`PlanDown`) transactional `MigrateUp` and `RollbackSteps` staying strictly inside L2 dependencies (`db`, `sql_builder`, `gen_kit`).
- **Pre-allocation budgets (`OrmLimits`)**: enforces `maxSqlFileBytes`, `maxQueries`, `maxParams`, `maxPageSize`, `maxConditions`, `maxColumns`, and `maxEntities`.
- **Direct `gen_kit.*` calls**: avoids module-alias indirection for `std.gen` compatibility.

## Installation

Add `orm` and its companion packages to `lin.toml` (using underscore aliases for hyphenated package names):

```toml
[dependencies]
"lin-community/orm" = "0.1.4"
"lin-community/db" = ">=0.2.0"
sql_builder = { pkg = "lin-community/sql-builder", version = ">=0.1.0" }
gen_kit = { pkg = "lin-community/gen-kit", version = ">=0.1.0" }
```

## Quick Start

### 1. Entity annotations (`@Table`, `@Id`, `@Column`, `@SoftDelete`, `@Version`)

```lin
import orm

@Table("sys_user")
pub struct SysUser {
	@Id
	pub id: I64
	@Column("user_name")
	pub userName: String
	@SoftDelete("del_flag")
	pub delFlag: I64
	@Version("version")
	pub version: I64
}
```

### 2. Fluent `QueryWrapper` with allowlist sorting & pagination

```lin
import db
import orm
import sql_builder

let allowed: List[String] = ["id", "created_at"]
let built = try orm.QueryWrapper.New("sys_user")
	.Select(["id", "user_name"])
	.WithSoftDelete("del_flag", 0)
	.EqInt("tenant_id", 42)
	.Like("user_name", "ali%")
	.OrderByAllowed("created_at", true, allowed.AsSlice())
	.Page(orm.PageRequest.New(1, 20))
	.BuildSelect(db.DbDialect.Postgres)
```

### 3. SQL-First (`sqlc`) templates

```lin
import db
import orm

let sqlFile = """
-- name: GetUserById :one
SELECT id::bigint, user_name FROM sys_user WHERE id = :id AND owner_id = :id;
"""
let queries = try orm.ParseSqlQueries(sqlFile)
let params = Map[String, db.DbValue].New()
params.Set("id", db.DbValue.Int(7))
let pg = try orm.CompileSqlQuery(queries[0], db.DbDialect.Postgres, params)
// pg.sql == "SELECT id::bigint, user_name FROM sys_user WHERE id = $1 AND owner_id = $1;"
```

Generate a typed Lin repository module from parsed templates:

```lin
let source = try orm.GenerateSqlcModule(queries, "users_repo")
```

## Public API Summary

- Errors & limits: `OrmErrorKind`, `OrmError`, `OrmLimits`, `CheckIdent`, `CheckSimpleIdent`, `CheckOptimisticLock`
- Attributes (`src/attrs.lin`): `@Table`, `@Id`, `@Column`, `@SoftDelete`, `@Version`
- Pagination: `PageRequest`, `PageResult[T]`
- Query wrapper: `QueryWrapper` (`New`, `WithLimits`, `Select`, `Set`, `SetInt`, `SetText`, `SetBool`, `SetNull`, `WithSoftDelete`, `Eq`, `EqInt`, `EqText`, `Ne`, `Gt`, `Gte`, `Lt`, `Lte`, `Like`, `InInts`, `IsNull`, `IsNotNull`, `OrderByAllowed`, `Page`, `OrderByPageAllowed`, `BuildSelect`, `BuildCount`, `BuildUpdate`, `BuildDelete`, `BuildSoftDelete`)
- SQL-First: `SqlCmdKind` (`One`, `Many`, `Exec`), `ParsedSqlQuery`, `ParseSqlQueries`, `ParseSqlQueriesWithLimits`, `CompileSqlQuery`, `CompileSqlQueryWithLimits`, `GenerateSqlcModule`
- Entity codegen (`@file:When(BuildTarget.HAS_FS && BuildTarget.HAS_PROCESS)`): `GenerateOrmFromSnapshot`
- Sessions & transactions: `OrmSession` (`FromDatabase`, `FromPool`, `FromPoolWithLimits`, `Database`, `Dialect`, `Limits`, `PoolStats`, `Query`, `Exec`, `QueryBuilt`, `ExecBuilt`, `QueryWrapperRows`, `ExecUpdate`, `ExecDelete`, `WithTx`, `Close`), `OrmTx` (`RawTx`, `Dialect`, `Query`, `Exec`, `QueryBuilt`, `ExecBuilt`, `QueryWrapperRows`, `ExecUpdate`, `ExecDelete`)
- Batch eager preloading: `PreloadHasMany`, `PreloadHasManyStr`, `PreloadBelongsTo`, `PreloadBelongsToStr`
- Schema migrator: `DEFAULT_MIGRATIONS_TABLE`, `SchemaMigrationResult`, `SchemaMigrator` (`New`, `WithTable`, `TableName`, `EnsureTable`, `ListApplied`, `PlanPending`, `MigrateUp`, `RollbackSteps`)

## Security Guarantees

- Named `:param` scanning ignores colons inside single-quoted (`''`), double-quoted (`""`), and backtick-quoted (`` `` ``) segments, `--` line comments, nested `/* ... */` block comments, and PostgreSQL `::` casts. Unclosed strings or comments return `OrmErrorKind.InvalidSqlTemplate`.
- `BuildUpdate`, `BuildDelete`, and `BuildSoftDelete` strictly reject calls without a `WHERE` clause (`OrmErrorKind.UnsafeQuery`).
- `OrderByAllowed` rejects any column not in the explicit allowlist or failing strict `[A-Za-z_][A-Za-z0-9_]*` (max 2 dot segments) validation. Passing non-empty `PageRequest.orderBy` to `Page` without prior allowlist validation also returns `OrmErrorKind.UnsafeQuery`.
- Optimistic locking helpers return `OrmErrorKind.OptimisticLockConflict` when `rowsAffected == 0`.

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` (`lin 0.20.2`, `aarch64-macos`):

| Benchmark | Median | Mean | +/- | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseSqlTemplate100` | 1.3 ms | 1.4 ms | 17.8% | 93.1 KB | 1123 |
| `BenchCompileSqlQueryPostgres` | 15.3 us | 15.3 us | 5.5% | 1.0 KB | 12 |
| `BenchQueryWrapperSelect` | 38.8 us | 40.6 us | 13.8% | 4.4 KB | 35 |
| `BenchPageBuild100` | 2.4 ms | 2.4 ms | 2.0% | 178.6 KB | 2507 |

## Verification

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## Known Limitations

- Lazy-loading relation graphs are intentionally out of scope; use `PreloadHasMany`/`PreloadBelongsTo` for explicit batch eager loading or the SQL-First `.sql` template mode for complex `JOIN` and reporting queries.
- `GenerateOrmFromSnapshot` is gated behind `@file:When(BuildTarget.HAS_FS && BuildTarget.HAS_PROCESS)` because it depends on `std.gen`; the attributes, `QueryWrapper`, pagination, and `sqlc` parser/codegen modules remain pure and target-independent.
- Generated `FromRow` supports `I64`, `I32`, `String`, `Bool`, `F64`, and `List[U8]` fields; other types emit a generator error diagnostic.

## License

Apache-2.0. See [LICENSE](LICENSE).
