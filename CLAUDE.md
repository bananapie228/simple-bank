# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Go "simple bank" backend (module `github.com/techschool/simplebank`) built on PostgreSQL, golang-migrate and sqlc.

## Commands

Commands live in the `Makefile`. Local setup, in order:

```bash
make postgres     # docker container "local-postgres", password mysecretpassword, port 5432
make createdb     # creates database simple_bank
make migrateup    # applies db/migration (needs the `migrate` CLI)
```

- `make sqlc` regenerates Go code after any change to `db/query/*.sql` or `db/migration/*.sql`.
- `make test` runs `go test -v -cover ./...`. Single test: `go test -v -run TestTransferTx ./db/sqlc`.
- Tests hit a live database: `db/sqlc/main_test.go` connects to the hardcoded `simple_bank` URL in `TestMain`, so Postgres must be running and migrated first.

## Architecture

- `db/migration/` is the schema source of truth (golang-migrate `up`/`down` pairs). sqlc also reads it as its schema (`sqlc.yaml`).
- `db/query/` holds annotated SQL (`-- name: X :one|:many|:exec`); sqlc turns each into a method on `Queries` in `db/sqlc/`.
- `db/sqlc/` (package `db`) mixes generated and hand-written code:
  - Generated, edit via SQL + `make sqlc`: `db.go`, `models.go`, `querier.go`, `*.sql.go`.
  - Hand-written: `store.go` and the `*_test.go` files.
- `Store` (`store.go`) embeds `*Queries` and adds multi-query transactions. `execTx` runs a callback against a tx-scoped `Queries` and rolls back on error; transactions such as `TransferTx` are built on it.
- `util/random.go` generates random owners, amounts and currencies for test fixtures.
