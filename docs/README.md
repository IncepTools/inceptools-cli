---
hide:
  - navigation
---

# inceptools

**A zero-dependency database migration CLI for Go.**

Plain SQL migrations, versioned and tracked in your database, configured by one
JSON file. Five engines, no ORM in your application, and nothing to install
beside the binary.

[Get started :material-arrow-right:](quick-start.md){ .md-button .md-button--primary }
[Install](install.md){ .md-button }

---

<div class="grid cards" markdown>

-   :material-rocket-launch: **Quick start**

    ---

    From an empty directory to an applied migration in four commands.

    [:material-arrow-right: Walk through it](quick-start.md)

-   :material-download: **Install**

    ---

    Install script, `go install`, `.deb`, or a pre-built binary.

    [:material-arrow-right: Pick a method](install.md)

-   :material-console: **Commands**

    ---

    Every command, every flag, and what the exit codes mean.

    [:material-arrow-right: Read the reference](commands.md)

-   :material-cog: **Configuration**

    ---

    `icpt.json`, the five dialects, and running several databases at once.

    [:material-arrow-right: Configure it](configuration.md)

-   :material-sync: **How sync works**

    ---

    The two-phase apply — and the `DROP`s in phase A you should know about.

    [:material-arrow-right: Understand sync](sync.md)

-   :material-github: **Source**

    ---

    Issues, pull requests and releases.

    [:material-arrow-right: On GitHub](https://github.com/IncepTools/inceptools-cli)

</div>

---

## In one minute

```bash
inceptools init                 # migrations/ and icpt.json
inceptools create               # prompts for a topic, writes the .sql pair
export DATABASE_URL="postgres://user:pass@localhost:5432/mydb?sslmode=disable"
inceptools migrate              # apply everything pending
inceptools down -steps 1        # undo the last one
```

## The model

`inceptools` manages a directory of `.up.sql` / `.down.sql` files and a
`schema_migrations` table. It applies what is pending, records what it applied,
and rolls back what you deleted. That is the whole model.

It does not generate migrations from Go structs, does not require an ORM in
your application, and does not run as a service. The database drivers are
compiled into the binary.

| Supports | |
|---|---|
| PostgreSQL | `postgres`, `pg` |
| MySQL | `mysql` |
| SQLite | `sqlite` |
| SQL Server | `sqlserver`, `mssql` |
| ClickHouse | `clickhouse` |

## What it is not

!!! warning "Read [How sync works](sync.md) before pointing this at production"
    Deleting a migration file causes the next `migrate` to **roll it back** —
    `DROP` statements included. That is the intended behaviour locally and
    rarely what you want on a shared database.

- **Not a schema differ.** It will not inspect your models and write SQL for
  you. You write the SQL; it runs it in order.
- **Not multi-tenant aware.** One `schema_migrations` table per configured
  database, nothing finer.
- **Not transactional across migrations.** A failure stops the run; migrations
  already applied stay applied.
