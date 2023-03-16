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