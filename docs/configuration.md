# Configuration

`icpt.json` lives in your project root and is the only configuration file.

## A single database

```json
{
  "env_variable": "DATABASE_URL",
  "migration_path": "./migrations",
  "dialect": "postgres"
}
```

| Key | Default | Description |
|---|---|---|
| `env_variable` | `DATABASE_URL` | Name of the environment variable holding the DSN. The CLI reads the variable; it never stores the DSN itself. |
| `migration_path` | `./migrations` | Directory holding the SQL files. |
| `dialect` | `postgres` | One of the values in the table below. |

The DSN is deliberately *not* a key in this file — `icpt.json` is meant to be
committed, and credentials are not.

## Supported dialects

| Database | `dialect` values | Driver |
|---|---|---|
| PostgreSQL | `postgres`, `pg` | `gorm.io/driver/postgres` |
| MySQL | `mysql` | `gorm.io/driver/mysql` |
| SQLite | `sqlite` | `github.com/glebarez/sqlite` |
| SQL Server | `sqlserver`, `mssql` | `gorm.io/driver/sqlserver` |
| ClickHouse | `clickhouse` | `gorm.io/driver/clickhouse` |

All drivers are compiled into the binary. There is nothing extra to install.

## Several databases

Replace the flat keys with a `databases` map:

```json
{
  "dialect": "postgres",
  "databases": {
    "global": {
      "env_variable": "DATABASE_URL",
      "migration_path": "./migrations/global"
    },
    "regional": {
      "env_variable": "REGIONAL_DATABASE_URL",
      "migration_path": "./migrations/regional",
      "dialect": "mysql"
    }
  }
}
```

- A per-database `dialect` overrides the top-level one. Mixed engines in one
  project are fine.
- `migration_path` defaults to `./migrations/<name>` when omitted.
- Each database keeps its **own** `schema_migrations` table and its own version
  sequence. Version `000001` in `global` has nothing to do with `000001` in
  `regional`.

```bash
inceptools migrate                     # every configured database
inceptools migrate -db regional        # just one
inceptools create -db regional         # a migration for one database
inceptools down -db regional -steps 1  # rollback needs an explicit -db
```

## The history table

Each database gets a `schema_migrations` table recording the version, the
topic, when it was applied, and the down-script as it stood at apply time.

Storing the down-script rather than re-reading the file is what lets
[sync](sync.md) roll back a migration whose file no longer exists.
