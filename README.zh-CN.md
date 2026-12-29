# orm

[English](README.md) | 简体中文

纯 Lin 编译期零反射 ORM，融合 **MyBatis-Plus 实体代码生成**（`std.gen`）、**`sqlc` SQL-First 模板** 与基于 [`sql-builder`](https://github.com/lin-community/sql-builder) 和 [`db`](https://github.com/lin-community/db) 的流式 **`QueryWrapper`**。

适用于 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`。

## 核心特性

- **自定义实体注解（`src/attrs.lin`）**：基于 `@Attribute` 声明 `@Table`、`@Id`、`@Column`、`@SoftDelete`、`@Version`，零运行时反射开销。
- **编译期实体代码生成（`GenerateOrmFromSnapshot`）**：消费 `std.gen.Snapshot`，生成强类型表/列常量、`FromRow`、`Insert`、`SelectById`、`UpdateById`（支持乐观锁 `version = version + 1` 与 `WHERE version = current`）、`ExecUpdateById`（`rowsAffected == 0` 返回 `OptimisticLockConflict`）、`DeleteById`（自动区分软删除 `UPDATE` 与硬 `DELETE`）以及 `SelectPage`。
- **SQL-First `sqlc` 模式（`ParseSqlQueries`、`CompileSqlQuery`、`GenerateSqlcModule`）**：解析 `-- name: <FnName> :one|:many|:exec` 模板，自动转换为 PostgreSQL `$1`（重复参数复用编号）或 MySQL/SQLite `?` 占位符，词法扫描器严格跳过单引号/双引号/反引号字符串、`--` 行注释、嵌套 `/* ... */` 块注释与 PostgreSQL `::` 类型转换。
- **安全 `QueryWrapper` 与分页（`PageRequest`、`PageResult[T]`）**：全部谓词值经 `sql_builder.Cond` 参数化绑定；默认禁止无 `WHERE` 的 `UPDATE`/`DELETE`/软删除（返回 `OrmErrorKind.UnsafeQuery`）；排序列必须经 `OrderByAllowed` 白名单校验；分页大小受 `OrmLimits.maxPageSize` 硬约束。
- **连接池会话与事务（`OrmSession`、`OrmTx`）**：提供 `OrmSession.FromPool` / `FromDatabase`、`PoolStats()` 透传、`QueryWrapperRows` / `ExecUpdate` / `ExecDelete` 以及完整保留 `OrmErrorKind` 的 `WithTx` 回滚保护。
- **无 N+1 批量预加载（`PreloadHasMany`、`PreloadBelongsTo`）**：键去重后经 `sql_builder` 执行单次参数化 `IN (...)` 批量查询，覆盖 `I64` 与 `String` 外键（含 `*Str` 变体），内置标识符与 `maxParams` 预算校验。
- **L2 Schema DDL 迁移器（`SchemaMigrator`）**：基于 `sql_builder.PlanUp`/`PlanDown` 的校验和保护事务级 `MigrateUp` 与 `RollbackSteps`，严格保持在 L2 依赖边界（`db`、`sql_builder`、`gen_kit`）内。
- **分配前硬预算（`OrmLimits`）**：限制 `maxSqlFileBytes`、`maxQueries`、`maxParams`、`maxPageSize`、`maxConditions`、`maxColumns`、`maxEntities`。
- **直调 `gen_kit.*`**：避免别名间接引用，规避 `std.gen` 已知别名限制。

## 安装

在 `lin.toml` 中添加依赖（含连字符包名请使用下划线内联表别名）：

```toml
[dependencies]
"lin-community/orm" = "0.1.6"
"lin-community/db" = ">=0.2.0"
sql_builder = { pkg = "lin-community/sql-builder", version = ">=0.1.0" }
gen_kit = { pkg = "lin-community/gen-kit", version = ">=0.1.0" }
```

## 快速上手

### 1. 实体注解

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

### 2. 流式 `QueryWrapper`（排序白名单 + 分页）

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

### 3. SQL-First（`sqlc`）模板解析与编译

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

生成强类型仓库模块代码：

```lin
let source = try orm.GenerateSqlcModule(queries, "users_repo")
```

## 公开 API 概览

- 错误与预算：`OrmErrorKind`、`OrmError`、`OrmLimits`、`CheckIdent`、`CheckSimpleIdent`、`CheckOptimisticLock`
- 实体注解（`src/attrs.lin`）：`@Table`、`@Id`、`@Column`、`@SoftDelete`、`@Version`
- 分页：`PageRequest`、`PageResult[T]`
- 查询包装器：`QueryWrapper`（`New`、`WithLimits`、`Select`、`Set`、`SetInt`、`SetText`、`SetBool`、`SetNull`、`WithSoftDelete`、`WithSoftDeleteNull`、`WithTenantInt`、`WithTenantStr`、`WithOptimisticLock`、`Eq`、`EqInt`、`EqText`、`Ne`、`Gt`、`Gte`、`Lt`、`Lte`、`Like`、`InInts`、`InStrings`、`IsNull`、`IsNotNull`、`OrderByAllowed`、`Page`、`OrderByPageAllowed`、`BuildSelect`、`BuildSelectInto`、`BuildCount`、`BuildCountInto`、`BuildUpdate`、`BuildUpdateInto`、`BuildDelete`、`BuildDeleteInto`、`BuildSoftDelete`、`BuildSoftDeleteAt`）
- SQL-First：`SqlCmdKind`（`One`、`Many`、`Exec`）、`ParsedSqlQuery`、`ParseSqlQueries`、`ParseSqlQueriesWithLimits`、`ParseSqlQueriesInto`、`CompileSqlQuery`、`CompileSqlQueryWithLimits`、`CompileSqlQueryInto`、`CompileSqlQueryIntoWithLimits`、`GenerateSqlcModule`
- 实体代码生成（`@file:When(BuildTarget.HAS_FS && BuildTarget.HAS_PROCESS)`）：`GenerateOrmFromSnapshot`
- 会话与事务：`OrmSession`（`FromDatabase`、`FromPool`、`FromPoolWithLimits`、`Database`、`Dialect`、`Limits`、`PoolStats`、`Query`、`Exec`、`QueryBuilt`、`ExecBuilt`、`QueryWrapperRows`、`ExecUpdate`、`ExecDelete`、`WithTx`、`Close`）、`OrmTx`（`RawTx`、`Dialect`、`Query`、`Exec`、`QueryBuilt`、`ExecBuilt`、`QueryWrapperRows`、`ExecUpdate`、`ExecDelete`）
- 批量预加载：`PreloadHasMany`、`PreloadHasManyStr`、`PreloadBelongsTo`、`PreloadBelongsToStr`
- Schema 迁移器：`DEFAULT_MIGRATIONS_TABLE`、`SchemaMigrationResult`、`SchemaMigrator`（`New`、`WithTable`、`TableName`、`EnsureTable`、`ListApplied`、`PlanPending`、`MigrateUp`、`RollbackSteps`）

## 安全保证

- `:param` 扫描器忽略单引号（`''`）、双引号（`""`）、反引号（`` `` ``）内的冒号，忽略 `--` 行注释、嵌套 `/* ... */` 块注释及 PostgreSQL `::` 类型转换；未闭合的字符串或注释返回 `OrmErrorKind.InvalidSqlTemplate`。
- `BuildUpdate`、`BuildDelete`、`BuildSoftDelete` 在缺少 `WHERE` 条件时一律拒绝并返回 `OrmErrorKind.UnsafeQuery`。
- `OrderByAllowed` 严格校验白名单及 `[A-Za-z_][A-Za-z0-9_]*`（最多两段）标识符；向 `Page` 传入未经 `OrderByAllowed` 校验的非空 `PageRequest.orderBy` 同样返回 `OrmErrorKind.UnsafeQuery`。
- 乐观锁更新辅助函数在 `rowsAffected == 0` 时返回 `OrmErrorKind.OptimisticLockConflict`。

## 性能基准

基于 `lin bench . --samples 5 --time 200ms` 实测（`Lin 0.22.0-rc.1`，`aarch64-macos` Apple Silicon）：

| 基准项 | `0.1.5` 基线 | `0.1.6` 优化后 | 加速比 | B/op（`0.1.5 -> 0.1.6`） | allocs/op（`0.1.5 -> 0.1.6`） |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseSqlTemplate100` | 166.8 us | 117.7 us | **1.42x** | 59.9 KB -> 38.8 KB | 811 -> 421 |
| `BenchCompileSqlQueryPostgres` | 2.4 us | 1.6 us | **1.50x** | 800 B -> 610 B | 10 -> 5 |
| `BenchCompileSqlQueryPostgresInto`（零分配） | 2.4 us（分配版） | 1.1 us | **2.18x** | 800 B -> **0 B** | 10 -> **0** |
| `BenchQueryWrapperSelect` | 7.4 us | 3.6 us | **2.06x** | 4.4 KB -> 735 B | 35 -> 7 |
| `BenchQueryWrapperSelectInto`（零分配） | 7.4 us（分配版） | 1.7 us | **4.35x** | 4.4 KB -> **0 B** | 35 -> **0** |
| `BenchPageBuild100` | 451.0 us | 250.3 us | **1.80x** | 178.2 KB -> 49.9 KB | 2501 -> 699 |

## 本地验证

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 已知限制

- 暂不包含延迟加载关联图；显式批量预加载请使用 `PreloadHasMany`/`PreloadBelongsTo`，复杂 `JOIN` 与报表查询请使用 SQL-First `.sql` 模板模式。
- `GenerateOrmFromSnapshot` 因依赖 `std.gen` 门控于 `@file:When(BuildTarget.HAS_FS && BuildTarget.HAS_PROCESS)`；自定义注解、`QueryWrapper`、分页及 `sqlc` 解析/代码生成模块保持跨目标纯 Lin 可用。
- 生成的 `FromRow` 当前支持 `I64`、`I32`、`String`、`Bool`、`F64` 与 `List[U8]` 字段类型，其余类型会在代码生成阶段产出错误诊断。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
