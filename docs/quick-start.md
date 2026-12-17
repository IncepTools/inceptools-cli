# Quick start

From an empty project to an applied migration.

## 1. Initialise

```bash
inceptools init
```

Creates a `migrations/` directory and an `icpt.json` beside it:

```json
{
  "env_variable": "DATABASE_URL",
  "migration_path": "./migrations",
  "dialect": "postgres"
}
```

Set `dialect` to match your database — see [Configuration](configuration.md).

## 2. Create a migration

```bash
inceptools create
# Enter migration topic: create_users_table
```

Writes a numbered pair:

```
migrations/000001_create_users_table.up.sql
migrations/000001_create_users_table.down.sql
```

Fill in the up-script:

```sql
CREATE TABLE users (
    id    SERIAL PRIMARY KEY,
    name  VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

And the down-script, which must undo exactly what the up-script did:

```sql
DROP TABLE IF EXISTS users;
```

!!! tip "Write the down-script now, not later"
    The down-script is stored when the migration is applied and is what
    [sync](sync.md) runs if the file is ever removed. An empty or wrong
    down-script turns a rollback into a stuck database.

## 3. Apply

```bash
export DATABASE_URL="postgres://user:pass@localhost:5432/mydb?sslmode=disable"
inceptools migrate
```

Or pass the DSN directly — it overrides the environment variable:

```bash
inceptools migrate "postgres://user:pass@localhost:5432/mydb?sslmode=disable"
```

## 4. Roll back

```bash
inceptools down -steps 1   # the most recent migration
inceptools down            # all of them
```

## Next

- [Commands](commands.md) for the full flag reference.
- [Configuration](configuration.md) to add a second database.
- [How sync works](sync.md) before you run this against anything shared.
