# Create Database ERD 

First, create the schema in [dbdiagram.io](https://dbdiagram.io) using the code below: 

```sql
Table accounts as A {
  id bigserial [pk]
  owner varchar [not null]
  balance bigint [not null]
  currency varchar [not null]
  created_at timestamptz [not null, default: `now()`]

  Indexes {
    owner
  }
}

Table entries {
  id bigserial [pk]
  account_id bigint [ref: > A.id, not null]
  amount bigint [not null, note: 'can be negative or positive']
  created_at timestamptz [not null, default: `now()`]

  Indexes {
    account_id
  }
}

Table transfers {
  id bigserial [pk]
  from_account_id bigint [ref: > A.id, not null]
  to_account_id bigint [ref: > A.id, not null]
  amount bigint [not null, note: 'must be positive']
  created_at timestamptz [not null, default: `now()`]

  Indexes {
    from_account_id
    to_account_id
    (from_account_id, to_account_id)
  }
}
```

# Postgres Script

Export to PostgreSQL for code to create the database schema.

``` sql
CREATE TABLE "accounts" (
  "id" bigserial PRIMARY KEY,
  "owner" varchar NOT NULL,
  "balance" bigint NOT NULL,
  "currency" varchar NOT NULL,
  "created_at" timestamptz NOT NULL DEFAULT (now())
);

CREATE TABLE "entries" (
  "id" bigserial PRIMARY KEY,
  "account_id" bigint NOT NULL,
  "amount" bigint NOT NULL,
  "created_at" timestamptz NOT NULL DEFAULT (now())
);

CREATE TABLE "transfers" (
  "id" bigserial PRIMARY KEY,
  "from_account_id" bigint NOT NULL,
  "to_account_id" bigint NOT NULL,
  "amount" bigint NOT NULL,
  "created_at" timestamptz NOT NULL DEFAULT (now())
);

CREATE INDEX ON "accounts" ("owner");

CREATE INDEX ON "entries" ("account_id");

CREATE INDEX ON "transfers" ("from_account_id");

CREATE INDEX ON "transfers" ("to_account_id");

CREATE INDEX ON "transfers" ("from_account_id", "to_account_id");

COMMENT ON COLUMN "entries"."amount" IS 'can be negative or positive';

COMMENT ON COLUMN "transfers"."amount" IS 'must be positive';

ALTER TABLE "entries" ADD FOREIGN KEY ("account_id") REFERENCES "accounts" ("id");

ALTER TABLE "transfers" ADD FOREIGN KEY ("from_account_id") REFERENCES "accounts" ("id");

ALTER TABLE "transfers" ADD FOREIGN KEY ("to_account_id") REFERENCES "accounts" ("id");

```

## Example Diagram

Check out this link to see live example from above - https://dbdiagram.io/d/64133003296d97641d8886c0. 

<img width="1423" alt="image" src="https://user-images.githubusercontent.com/11277317/225709788-c060570e-9b5d-41d8-a7d5-cb0da556c6d0.png">

Exported to PDF: [SimpleBankERD.pdf](https://github.com/CarrieKroutil/SimpleBank/files/10993994/SimpleBankERD.pdf)

# Run PostgreSQL in Docker

## Install Docker Desktop

First, install [Docker desktop](https://www.docker.com/products/docker-desktop). 
Confirm it is working in the terminal by running `docker --help`.

Quick Commands:
- `docker image ls` to list images
- `docker ps` to list containers

Quick Tip: Think of images as a cookie cutter and containers as cookies. 🍪 

## Postgres Setup

Browse to Docker Hub at hub.docker.com/_/postgres for documentation.

Run the latest alpine version script in the terminal to pull a smaller image. E.g. `docker pull postgres:15-alpine`.

- NOTE: To remove an image and start over, run: `docker rmi postgres`

## Start a Postress Instance

Start a container using this structure to set login creds and port forwarding: 

`docker run --name <container_name> -e <environment_variable> -p <host_ports:container_ports> -d <image>:<tag>`

- E.g `docker run --name postgres15 -e POSTGRES_USER=root -e POSTGRES_PASSWORD=password -p 5432:5432 -d postgres:15-alpine`

The default `postgres` user and database are created in the entry point with `initdb`.

- The postgres database is a default database meant for use by users, utilities, and third party applications. To learn more, check out [postgresql.org/docs](https://www.postgresql.org/docs)

## Connect to Postgres Console

To run command in the container, use this structure: `docker exec -it <container_name_or_id> <command> [args]`.

- `-it` tells docker to run the command as an interactive tty session
- `psql` is the command to run in the container to access the postgres console
- `-U root` to connect with the root user

To learn more, check out https://docs.docker.com/engine/reference/commandline/exec documentation.

Try it out: `docker exec -it postgres15 psql -U root`

- NOTE: Postgres trusts authentication from localhost and will not ask for root's password. (details in docker hub documentation link above)

Run `select now();` to see it work!

To quit the console, type `\q` + {enter key}.

### View Container Logs

Structure: `docker logs <container_name_or_id>`
Example: `docker logs postgres15`

# TablePlus

Use [TablePlus](https://tableplus.com) tool for database management in a GUI.

Create a new PostgreSQL connection with the following settings:
- Name: <container_name> --> postgres15
- Host: leave as localhost
- Port: use default that was mapped in the container, 5432
- User: <POSTGRES_USER> --> root
- Password: <POSTGRES_PASSWORD> --> password
- Database: Same as <POSTGRES_USER> --> root unless specified

Click "Test" and make sure the fields turn green to confirm it is working.
Click "Connect"

<img width="549" alt="image" src="https://user-images.githubusercontent.com/11277317/225729260-c9899b06-ae47-4e0a-ab8f-291b4b8a94e0.png">

# External Course Videos & Notes

The above notes are my summary while going through the following online content:

- YouTube -
    - Lecture #1: [Design DB schema and generate SQL code with dbdiagram.io](https://www.youtube.com/watch?v=rx6CPDK_5mU&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=1)
        - Documentation: https://dev.to/techschoolguru/design-db-schema-and-generate-sql-code-with-dbdiagram-io-4ko5
    - Lecture #2: [Install & use Docker + Postgres + TablePlus to create DB schema](https://www.youtube.com/watch?v=Q9ipbLeqmQo&list=PLy_6D98if3ULEtXtNSY_2qN21VCKgoQAE&index=2)
        - Documentation: https://dev.to/techschoolguru/install-use-docker-postgres-table-plus-to-create-db-schema-44he

- GitHub: https://github.com/techschool/simplebank
- Udemy: https://www.udemy.com/course/backend-master-class-golang-postgresql-kubernetes/

---
**Next Wiki Section** --> [002 SQL in Golang](https://github.com/CarrieKroutil/SimpleBank/wiki/002-SQL-in-Golang)