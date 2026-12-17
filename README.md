<div align="center">

<img src="https://raw.githubusercontent.com/IncepTools/brand/main/logo/mark-1024.png#gh-light-mode-only" alt="" width="76">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/logo/mark-dark-1024.png#gh-dark-mode-only" alt="" width="76">

# inceptools

**A zero-dependency database migration CLI for Go.**

Plain SQL migrations, versioned and tracked in your database. One JSON file of
configuration. Five databases. No ORM in your application, no DSL to learn, and
no runtime dependency beyond the binary itself.

[![ci](https://github.com/IncepTools/inceptools-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/IncepTools/inceptools-cli/actions/workflows/ci.yml)
[![latest](https://img.shields.io/github/v/release/IncepTools/inceptools-cli?color=0F141A&label=latest)](https://github.com/IncepTools/inceptools-cli/releases/latest)
[![license](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![go](https://img.shields.io/badge/go-1.26%2B-00ADD8?logo=go&logoColor=white)](https://go.dev/dl/)

[Documentation](https://inceptools.github.io/inceptools-cli/) · [Install](#install) · [Quick start](#quick-start) · [Configuration](#configuration) · [Commands](#commands) · [Examples](examples/)

</div>

---

## Why

Most migration tools ask you to adopt a framework, learn a DSL, or run a daemon.
This one asks for a directory of `.sql` files and a DSN.

What you get for that:

- **Plain SQL, both ways.** Every migration is an `.up.sql` and a `.down.sql`.
  Nothing is generated from model structs, so what you review is what runs.
- **A real history table.** Each database keeps its own `schema_migrations`
  table, so applied state lives next to the schema it describes, not in a file
  someone can forget to commit.
- **Sync, not just apply.** Delete a migration file and the next run rolls it
  back using the stored down-script before applying anything new. Your schema
  tracks your repository rather than drifting from it.
- **Multiple databases in one project.** Declare them in `icpt.json` and migrate
  all of them, or one at a time.

## Install

### Install script

```bash
curl -fsSL https://raw.githubusercontent.com/IncepTools/inceptools-cli/main/install.sh | bash
```

The script also updates and uninstalls — run it with `--help` for the options.

### Go

```bash
go install github.com/IncepTools/inceptools-cli@latest
```

> **Note**
> `go install` names the binary after the module, so this installs
> **`inceptools-cli`**, not `inceptools`. The examples below use `inceptools`,
> the name used by every other install method. Either rename it or substitute
> as you read.

### Debian and Ubuntu

Download the `.deb` from the [latest release](https://github.com/IncepTools/inceptools-cli/releases/latest):

```bash
sudo dpkg -i inceptools_*.deb
```

### Pre-built binaries

Archives for macOS, Linux and Windows on amd64 and arm64 are attached to every
[release](https://github.com/IncepTools/inceptools-cli/releases/latest).

### Homebrew

Not yet available. [`Formula/inceptools.rb`](Formula/inceptools.rb) exists in
this repository but has not been published to
[IncepTools/homebrew-tap](https://github.com/IncepTools/homebrew-tap), which
currently carries only `icpt`. Use the install script or `go install` until it
lands.

## Quick start

```bash
inceptools init
```

Creates `migrations/` and an `icpt.json` beside it.

```bash
inceptools create
# Enter migration topic: create_users_table
#
# Created:
#   migrations/000001_create_users_table.up.sql
#   migrations/000001_create_users_table.down.sql
```

Fill them in — `000001_create_users_table.up.sql`:

```sql
CREATE TABLE users (
    id    SERIAL PRIMARY KEY,
    name  VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

and `000001_create_users_table.down.sql`:

```sql
DROP TABLE IF EXISTS users;
```

Then apply them:

```bash
export DATABASE_URL="postgres://user:pass@localhost:5432/mydb?sslmode=disable"
inceptools migrate
```

Or pass the DSN directly, which overrides the environment variable:

```bash
inceptools migrate "postgres://user:pass@localhost:5432/mydb?sslmode=disable"
```

To undo the last one:

```bash
inceptools down -steps 1
```

## Commands

| Command | What it does |
|---|---|
| `inceptools init` | Create `migrations/` and `icpt.json`. |
| `inceptools create [-db <name>]` | Prompt for a topic and write the `.up.sql`/`.down.sql` pair. |
| `inceptools migrate [-db <name>] [dsn]` | Sync, then apply every pending migration. With no `-db`, migrates every configured database. |
| `inceptools down [-db <name>] [-steps N] [dsn]` | Roll back `N` migrations, or all of them when `-steps` is omitted. |
| `inceptools update` | Replace the binary with the latest release. |
| `inceptools version` | Print the version. Also `-v` / `--version`. |

A positional `dsn` always wins over the environment variable named in
`icpt.json`. When more than one database is configured, `down` requires an
explicit `-db` — rolling back everything by accident should take a deliberate
keystroke.

## Configuration

`icpt.json` sits in your project root.

```json
{
  "env_variable": "DATABASE_URL",
  "migration_path": "./migrations",
  "dialect": "postgres"
}
```

| Key | Default | Description |
|---|---|---|
| `env_variable` | `DATABASE_URL` | Environment variable holding the DSN. |
| `migration_path` | `./migrations` | Where the SQL files live. |
| `dialect` | `postgres` | One of the dialects below. |

### Several databases

Replace the flat keys with a `databases` map. Each entry carries its own
environment variable and migration directory, and may override the top-level
`dialect`.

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

`migration_path` defaults to `./migrations/<name>`. Each database gets its own
`schema_migrations` table.

```bash
inceptools migrate                     # every configured database
inceptools migrate -db regional        # just one
inceptools create -db regional         # a migration for one database
inceptools create                      # prompts you to choose
inceptools down -db regional -steps 1  # rollback needs an explicit -db
```

### Supported databases

| Database | `dialect` values | Driver |
|---|---|---|
| PostgreSQL | `postgres`, `pg` | `gorm.io/driver/postgres` |
| MySQL | `mysql` | `gorm.io/driver/mysql` |
| SQLite | `sqlite` | `github.com/glebarez/sqlite` |
| SQL Server | `sqlserver`, `mssql` | `gorm.io/driver/sqlserver` |
| ClickHouse | `clickhouse` | `gorm.io/driver/clickhouse` |

Drivers are compiled in — "zero-dependency" means nothing to install alongside
the binary, not that it speaks every database over the wire by magic.

## How sync works

`inceptools migrate` runs in two phases.

**Phase A — cleanup.** It compares the `schema_migrations` table against the
files on disk. Any migration recorded as applied whose file has since been
deleted is rolled back, newest first, using the down-script stored when it was
applied.

**Phase B — apply.** Every migration that is new, or was rolled back in phase A,
is applied in version order.

The effect is that your schema follows your repository. Checking out an older
branch and running `migrate` walks the database back to match it.

> **Warning**
> Phase A executes `DROP`s. Deleting a migration file from a branch that has
> already been applied to a shared database will roll it back on the next run.
> On production, prefer a new migration that reverses the change.

## Project layout

```
your-project/
├── icpt.json
└── migrations/
    ├── 000001_create_users.up.sql
    ├── 000001_create_users.down.sql
    ├── 000002_add_email.up.sql
    └── 000002_add_email.down.sql
```

## Examples

Runnable integrations in [`examples/`](examples/):

- [`go-project`](examples/go-project) — standard Go layout driven by a `Makefile`.
- [`nodejs-project`](examples/nodejs-project) — driven by npm scripts.

## Contributing

Bug reports and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
For anything substantial, open an issue first so we can agree the shape of it.

## Security

Please do not open a public issue for a vulnerability. See [SECURITY.md](SECURITY.md).

## License

GNU General Public License v3.0 — see [LICENSE](LICENSE) for the full text and
[COPYRIGHT](COPYRIGHT) for the notice.

Copyright © 2025 [IncepTools](https://github.com/IncepTools).

---

<div align="center">

<a href="https://github.com/DataDack">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/sponsor/sponsored-by-datadack-900.png#gh-light-mode-only" alt="Sponsored by DataDack" height="56">
<img src="https://raw.githubusercontent.com/IncepTools/brand/main/sponsor/sponsored-by-datadack-dark-900.png#gh-dark-mode-only" alt="Sponsored by DataDack" height="56">
</a>

<sub>

An <a href="https://github.com/IncepTools">IncepTools</a> project &middot; <a href="https://www.datadack.com">datadack.com</a> &middot; <a href="https://github.com/DataDack">github.com/DataDack</a>

</sub>
</div>
