# Go Migration Setup

Open https://github.com/golang-migrate/migrate --> [CLI Documentation](https://github.com/golang-migrate/migrate/tree/master/cmd/migrate)

On MacOS, run in terminal: `brew install golang-migrate`

Check it installed by running: `migrate -version` or `migrate help`

## Workspace Setup

- `mkdir simplebank` to create root folder
- `cd simplebank` change to new directory
- `mkdir -p db/migration` create a new folder
- `ls -l` see directory contents with a long listing format

## VS Code

- Open (or [install if needed](https://code.visualstudio.com/download)) VS Code. 
- Open "simplebank' directory.
- In db\migrations\ up script - add contents from dbdiagram.io's postgreSQL script
- In db\migrations\ down script - add the follow to revert those changes:

``` sql
DROP TABLE IF EXISTS entries;
DROP TABLE IF EXISTS transfers;
DROP TABLE IF EXISTS accounts;
```

### Docker Tips

- `docker ps` lists images
- `docker stop postgres` stops the container from running
- `docker ps -a` will show all containers, stopped or not
- `docker start postgres15` to start the container back up

## Create Database

Access bin\sh shell: 
- `docker exec -it postgres15 /bin/sh` as bash is not in this container

Inside the shell, we have access to all standard linux commands like `ls -l`
Also, since this is a Postgres container, we have CLI commands to interact with the Postgres server directly from the shell.

- `createdb --username=root --owner=root simple_bank` to create "simple_bank" database
- `psql simple_bank` to test a command and confirm it works!
- `dropdb simple_bank` to delete the database
- `exit` to get out of the container's shell

Alternatively, you can create db outside of the container using docker exec:
- `docker exec -it postgres15 createdb --username=root --owner=root simple_bank`
- `docker exec -it postgres15 psql -U root simple_bank`
- `\q` to exit shell

## Migration File

To create two files with the .sql extension stored in the migration directory using sequence versioning for file named "init_schema":

- `migrate create -ext sql -dir db/migration - seq init_schema`

This is a database best practice to have an up and down file to go from old to new and vice versa. 

## Makefile to Automate Steps

Create a `Makefile` at the root of simplebank and add the following code:

```
postgres:
	docker run --name postgres15 -e POSTGRES_USER=root -e POSTGRES_PASSWORD=password -p 5432:5432 -d postgres:15-alpine

createdb:
	docker exec -it postgres15 createdb --username=root --owner=root simple_bank

dropdb:
	docker exec -it postgres15 dropdb simple_bank
```

To test it out, in the terminal, run:

- `docker ps -a` to see all containers, running or not
- `docker stop postgres15` needs to be run if it is still running
- `docker rm postgress15` to remove the existing postgres15 container
- `make postgres` to create the container
- `make createdb` to create the db in the container

Confirm you have an empty database by connecting to it via TablePlus and connect to the "simple_bank" database.

Then run in terminal:
- `migrate -path db/migration -database "postgresql://root:password@localhost:5432/simple_bank?sslmode=disable" -verbose up`
    - The driver name `postgresql` used above can be changed to other options found in `migrate -help`
    - `root:password` used above is the user name and password combo
    - `localhost:5432` is the address
    - `simple_bank` is the database name
    - `sslmode=disabled` the postgres container does not enable SSL by default.
    - `-verbose` to print verbose logging
    - `up` argument to tell migrate to run the up script

Refresh (cmd + R) in TablePlus and confirm you now see 4 tables, including "schema_migrations" which tells us the last migration version run and the dirty column tells us if it failed or not. If it failed, you must manually fix the issue before any other migrations can be run.

Update the `Makefile` at the root of simplebank and add the following code:

```
migrateup:
	migrate -path db/migration -database "postgresql://root:password@localhost:5432/simple_bank?sslmode=disable" -verbose up

migratedown:
	migrate -path db/migration -database "postgresql://root:password@localhost:5432/simple_bank?sslmode=disable" -verbose down

.PHONY: postgres createdb dropdb migrateup migratedown
```

- NOTE: Adding .PHONY to a target will prevent Make from confusing the phony target with a file name. 

# SQL Options Go

1. Straight up SQL scripts --> https://pkg.go.dev/database/sql#DB.QueryContext. Can be error-prone due to it's manual nature.
2. [GORM](https://gorm.io) - the ORM lib for Go. Can be cumbersome to learn and slow at scale.
3. [SQLX](https://github.com/jmoiron/sqlx) - quite fast as standard lib and provides useful functions like Select.
4. ⭐ [SQLC](sqlc.dev) - very fast and easy to use, generates idiomatic code based on configuration, catches SQL query errors before generating codes. Downside is it only fully supports Postgres ATM. MySQL is experimental.

## Install SQLC

Check out the docs - https://docs.sqlc.dev/en/latest and code - https://github.com/kyleconroy/sqlc.

Open [sqlc install docs](https://github.com/kyleconroy/sqlc) and follow instructions: `brew install sqlc`.

Run `sqlc version` and `sqlc help` to see it work!

Great tutorial resource to check out: https://eltonminetto.dev/en/post/2022-10-22-creating-api-using-go-sqlc.

### SQLC SimpleBank Setup

In the simplebank directory in the terminal, run:
- `sqlc init` to create an empty sqlc.yaml file
- `code .` to open vscode to this file

Follow the [getting started instructions](https://docs.sqlc.dev/en/stable/tutorials/getting-started-postgresql.html#getting-started-with-postgresql) and update the `sqlc.yaml` file with [version 2](https://docs.sqlc.dev/en/latest/reference/config.html) settings. Example:

``` yaml
version: "2"
sql:
  - engine: "postgresql"
    queries: "db/query/"
    schema: "db/migration/"
    gen:
      go: # Addition settings: https://docs.sqlc.dev/en/latest/reference/config.html#go
        package: "db"
        out: "db/sqlc" 
        emit_json_tags: true
        emit_prepared_queries: false
        emit_interface: false
        emit_exact_table_names: false
```

- Run `sqlc generate` to generate Go code from the scripts or alternatively, run `make sqlc`.
- View the generated code under sqlc directory now... awesome!

## Go Setup

- In SimpleBank directory, run `go mod init {fullpathreponame}` to create `go.mod` file.
    - E.g. `go mod init github.com/carriekroutil/simplebank`
    - NOTE: This will get rid of the errors (red lines) in the db/sqlc/accounts.sql.go file.
- Run `go mod tidy` to install any dependencies.

# Generate Go CRUD from SQL

Check out the documentation next to each CRUD script to learn more:

``` SQL

-----------------------------------------------------------------------------------------------------
-- Learn more: https://docs.sqlc.dev/en/latest/howto/insert.html#returning-columns-from-inserted-rows
-----------------------------------------------------------------------------------------------------
-- name: CreateAccount :one
INSERT INTO accounts (
  owner, balance, currency
) VALUES (
  $1, $2, $3
)
RETURNING *;

--------------------------------------------------------------------------------
-- Learn more: https://docs.sqlc.dev/en/latest/howto/select.html#retrieving-rows
--------------------------------------------------------------------------------
-- name: GetAccount :one
SELECT * FROM accounts
WHERE id = $1 LIMIT 1;

--------------------------------------------------------------------------------
-- Learn more: https://docs.sqlc.dev/en/latest/howto/select.html#retrieving-rows
--------------------------------------------------------------------------------
-- name: ListAccounts :many
SELECT * FROM accounts
ORDER BY id
LIMIT $1 -- number of rows to retrieve
OFFSET $2 -- skip this many rows before starting to return the results
;

------------------------------------------------------------------------------------
-- Learn more: https://docs.sqlc.dev/en/latest/howto/update.html#multiple-parameters
------------------------------------------------------------------------------------
-- name: UpdateAccount :exec
UPDATE accounts SET balance = $2
WHERE id = $1;

-- name: UpdateAccountAndReturnRecord :one
UPDATE accounts SET balance = $2
WHERE id = $1
RETURNING *;


----------------------------------------------------------------
-- Learn more: https://docs.sqlc.dev/en/latest/howto/delete.html
----------------------------------------------------------------
-- name: DeleteAccount :exec
DELETE FROM accounts WHERE id = $1;

```

- Run `make sqlc` and view the generated code under sqlc directory... awesome!

# Unit Testing Go DB CRUD

- In the sqlc directory, create an account_test.go and main_test.go files.
- Click the "Run test" link above the account_test.go function.
- To fix the error: cannot connect to db:sql: unknown driver "postgres", we need to install the package:
    - Browse to https://github.com/lib/pq and get the install script: `go get github.com/lib/pq` to run in terminal.
- Add an import statement for the `pq` lib to main_test.go and prepend with an `_ ` to tell the go formatter to not remove it given it is not used.
- Click the "Run test" link again above the account_test.go function and it should now work with output:

```
Running tool: /usr/local/go/bin/go test -timeout 30s -run ^TestCreateAccount$ github.com/carriekroutil/simplebank/db/sqlc

ok  	github.com/carriekroutil/simplebank/db/sqlc	0.214s
```

- Run `go mod tidy` and now notice that the `go.mod` file no longer has an _indirect_ postfix for the pq package since it is used now.


- Browse to https://github.com/stretchr/testify and get the install script: `go get github.com/stretchr/testify`

Update Makefile to run all the tests along with code coverage, then give `make test` a try:

```
test:
	go test -v -cover ./...
```

---

# External Course Videos & Notes

The above notes are my summary while going through the following online content:

- YouTube -
    - Lecture #3: [How to write & run database migration in Golang](https://www.youtube.com/watch?v=0CYkrGIJkpw&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=3)
        - Documentation: https://dev.to/techschoolguru/how-to-write-run-database-migration-in-golang-5h6g
    - Lecture #4: [Generate CRUD Golang code from SQL | Compare db/sql, gorm, sqlx & sqlc](https://www.youtube.com/watch?v=prh0hTyI1sU&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=4)
    - Lecture #5: [Write unit tests for database CRUD with random data in Golang](https://www.youtube.com/watch?v=phHDfOHB2PU&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=5)
    - Lecture #6: [A clean way to implement database transaction in Golang](https://www.youtube.com/watch?v=gBh__1eFwVI&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=6)
    - Lecture #7: [DB transaction lock & How to handle deadlock in Golang](https://www.youtube.com/watch?v=G2aggv_3Bbg&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=7)
    - Lecture #8: [How to avoid deadlock in DB transaction? Queries order matters!](https://www.youtube.com/watch?v=qn3-5wdOfoA&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=8)
    - Lecture #9: [Deeply understand transaction isolation levels & read phenomena in MySQL & PostgreSQL](https://www.youtube.com/watch?v=4EajrPgJAk0&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=9)

- GitHub: https://github.com/techschool/simplebank
- Udemy: https://www.udemy.com/course/backend-master-class-golang-postgresql-kubernetes/

---
