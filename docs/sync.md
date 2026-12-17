# How sync works

`inceptools migrate` is not only "apply what is pending". It runs two phases,
and the first one is the part worth understanding.

## Phase A — cleanup

The CLI compares the `schema_migrations` table against the files on disk.

Any migration recorded as applied whose file is **no longer present** is rolled
back, newest first, using the down-script that was stored when it was applied.

## Phase B — apply

Every migration that is new, or that phase A just rolled back, is applied in
version order. Each success is recorded in `schema_migrations` along with its
down-script.

## Why

Your schema follows your repository. Switch to a branch that predates a
migration, run `migrate`, and the database walks back to match the branch. No
manual `down` bookkeeping while you move between feature branches.

## When this bites

!!! warning "Phase A executes DROP statements"
    On a shared or production database, deleting a migration file is a
    destructive act the next `migrate` will carry out. The usual symptom is a
    colleague's branch quietly dropping a table yours created.

Rules that keep this safe:

- **Locally**, delete freely. That is the feature.
- **On anything shared**, never delete an applied migration file. Write a new
  migration that reverses the change — the history stays append-only and
  everyone's `migrate` converges.
- **Treat applied migrations as immutable.** Editing the SQL of a migration
  that is already recorded will not re-run it; the table says it is applied.
  Write a follow-up migration instead.

## Failure behaviour

A migration that fails stops the run and exits non-zero. Anything applied
earlier in the same run stays applied and recorded — there is no cross-migration
transaction. Fix the SQL and run `migrate` again; it resumes from where it
stopped.

If you need a group of statements to be all-or-nothing, wrap them in a
transaction inside the migration file itself, where your database's own
semantics apply.
