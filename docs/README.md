# inceptools

A zero-dependency database migration CLI for Go. Plain SQL migrations,
versioned and tracked in your database, configured by one JSON file.

Start with [Install](install.md), then [Quick start](quick-start.md).

## What it is

`inceptools` manages a directory of `.up.sql` / `.down.sql` files and a
`schema_migrations` table. It applies what is pending, records what it applied,
and rolls back what you deleted. That is the whole model.

It does not generate migrations from Go structs, does not require an ORM in
your application, and does not run as a service. The database drivers are
compiled into the binary, so there is nothing to install beside it.

## What it is not

- **Not a schema differ.** It will not look at your models and write SQL for
  you. You write the SQL; it runs it in order.
- **Not a production safety net.** [Sync](sync.md) issues `DROP` statements when
  files disappear. That is exactly what you want locally and rarely what you
  want on a shared database — read that page before pointing it at production.
- **Not multi-tenant aware.** One `schema_migrations` table per configured
  database, nothing finer.

## Where to go next

| | |
|---|---|
| [Install](install.md) | Homebrew, script, `go install`, `.deb`, raw binaries. |
| [Quick start](quick-start.md) | From empty directory to applied migration. |
| [Commands](commands.md) | Every command and flag. |
| [Configuration](configuration.md) | `icpt.json`, dialects, multiple databases. |
| [How sync works](sync.md) | The two-phase apply, and when it bites. |
