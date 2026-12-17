# Commands

```
inceptools <command> [flags] [dsn]
```

A positional `dsn` always takes precedence over the environment variable named
in `icpt.json`.

## `init`

```bash
inceptools init
```

Creates `migrations/` and `icpt.json` in the current directory. Safe to run in
a project that already has them — it will not overwrite your configuration.

## `create`

```bash
inceptools create [-db <name>]
```

Prompts for a topic, then writes `NNNNNN_<topic>.up.sql` and
`NNNNNN_<topic>.down.sql` into the migration directory. The number is the next
free version.

With several databases configured, `-db` chooses which one the migration
belongs to. Omit it and you are prompted.

## `migrate`

```bash
inceptools migrate [-db <name>] [dsn]
```

Runs [sync](sync.md): rolls back migrations whose files have been deleted, then
applies everything pending, in version order.

| Flag | Default | Meaning |
|---|---|---|
| `-db <name>` | every configured database | Restrict to one named database. |

## `down`

```bash
inceptools down [-db <name>] [-steps N] [dsn]
```

Rolls back applied migrations, newest first, using their stored down-scripts.

| Flag | Default | Meaning |
|---|---|---|
| `-steps N` | `0`, meaning all | How many migrations to roll back. |
| `-db <name>` | — | Required when more than one database is configured. |

!!! warning "`down` with no `-steps` rolls back everything"
    `-steps` defaults to `0`, which means *all*, not *none*. When several
    databases are configured, `-db` is mandatory precisely so that unwinding a
    whole schema takes a deliberate keystroke.

## `update`

```bash
inceptools update
```

Downloads the newest release and replaces the running binary. Use your package
manager instead if you installed through Homebrew or apt.

## `version`

```bash
inceptools version
inceptools -v
inceptools --version
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success — including "nothing to do". |
| non-zero | Configuration error, connection failure, or a migration that failed. The error is printed to stderr. |

A failing migration stops the run. Migrations already applied in that run stay
applied; fix the SQL and run `migrate` again.
