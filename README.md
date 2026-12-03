# Local databases (dev)

Shared Docker database instances for local projects. Pick Postgres, MySQL, or both — each engine has its own Compose file so you can start only what you need. Reuse across apps instead of spinning up a new DB per project.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

## Setup

Credentials and ports live in `.env` (gitignored). Copy the example and edit as needed:

```bash
cp .env.example .env
```

Docker Compose reads `.env` automatically when you run commands from this folder.

## Choose which DB to run

From this folder:

```bash
# Postgres
docker compose -f docker-compose.postgres.yaml up -d

# MySQL
docker compose -f docker-compose.mysql.yaml up -d
```

Both can run at the same time (different ports and volumes).

### Stop / remove / reset

Replace the file name with the engine you want:

```bash
# Stop (keeps data)
docker compose -f docker-compose.postgres.yaml stop
docker compose -f docker-compose.mysql.yaml stop

# Stop and remove the container (data volume is kept)
docker compose -f docker-compose.postgres.yaml down
docker compose -f docker-compose.mysql.yaml down

# Reset everything, including stored data
docker compose -f docker-compose.postgres.yaml down -v
docker compose -f docker-compose.mysql.yaml down -v
```

**Warning:** `down -v` deletes all data for that engine.

---

## Postgres

### Connection

Values come from your `.env` (`POSTGRES_*`). Defaults in `.env.example`:

| Setting  | Env var             | Example     |
| -------- | ------------------- | ----------- |
| Host     | —                   | `localhost` |
| Port     | `POSTGRES_PORT`     | `5431`      |
| User     | `POSTGRES_USER`     | `dev`       |
| Password | `POSTGRES_PASSWORD` | (your `.env`) |
| Database | `POSTGRES_DB`       | `dev-pgdb`  |

```
postgresql://<POSTGRES_USER>:<POSTGRES_PASSWORD>@localhost:<POSTGRES_PORT>/<POSTGRES_DB>
```

### What’s in `docker-compose.postgres.yaml`

| Key | Purpose |
| --- | --- |
| `postgres:18` | Postgres image version |
| `dev-postgres` | Fixed container name |
| `${POSTGRES_PORT}:5432` | Host port → container port `5432` (default host `5431` avoids clashing with a local Postgres on `5432`) |
| `POSTGRES_*` | Initial user, password, and database from `.env` (applied only on first start with an empty volume) |
| `postgres_data` | Named volume mounted at `/var/lib/postgresql` (required for Postgres 18+) |

> **Postgres 18+ note:** older tutorials mount at `/var/lib/postgresql/data`. That path is wrong for 18+ and causes a startup error. Data now lives under a versioned subdirectory (e.g. `18/docker`) inside `/var/lib/postgresql`.

### Useful commands

```bash
docker compose -f docker-compose.postgres.yaml logs -f postgres
docker exec -it dev-postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"
docker compose -f docker-compose.postgres.yaml ps
```

### Access the Postgres container / shell

Use one of these depending on what you need:

```bash
# Open a shell in the container
docker exec -it dev-postgres bash

# Open psql directly in the default database
docker exec -it dev-postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

Inside `psql`, useful shortcuts:

```sql
\conninfo  -- show current connection
\l         -- list databases
\dt        -- list tables in current database
\c         -- switch db connection
```

### Create a new Postgres database

Connect to the server first (use `postgres` as the admin DB for create/drop operations):

```bash
docker exec -it dev-postgres psql -U "$POSTGRES_USER" -d postgres
```

Then create and verify:

```sql
CREATE DATABASE my_project;
\l
```

Connect to the new DB:

```bash
docker exec -it dev-postgres psql -U "$POSTGRES_USER" -d my_project
```

### Drop a Postgres database safely

Do not connect to the DB you plan to drop. Connect to `postgres` first:

```bash
docker exec -it dev-postgres psql -U "$POSTGRES_USER" -d postgres
```

Then drop the target DB:

```sql
DROP DATABASE IF EXISTS my_project WITH (FORCE);
```

`WITH (FORCE)` disconnects active sessions before dropping.

---

## MySQL

### Connection

Values come from your `.env` (`MYSQL_*`). Defaults in `.env.example`:

| Setting       | Env var               | Example        |
| ------------- | --------------------- | -------------- |
| Host          | —                     | `localhost`    |
| Port          | `MYSQL_PORT`          | `3307`         |
| User          | `MYSQL_USER`          | `dev`          |
| Password      | `MYSQL_PASSWORD`      | (your `.env`)  |
| Database      | `MYSQL_DATABASE`      | `dev-mysqldb`  |
| Root password | `MYSQL_ROOT_PASSWORD` | (your `.env`)  |

```
mysql://<MYSQL_USER>:<MYSQL_PASSWORD>@localhost:<MYSQL_PORT>/<MYSQL_DATABASE>
```

### What’s in `docker-compose.mysql.yaml`

| Key | Purpose |
| --- | --- |
| `mysql:8.4` | MySQL image version |
| `dev-mysql` | Fixed container name |
| `${MYSQL_PORT}:3306` | Host port → container port `3306` (default host `3307` avoids clashing with a local MySQL on `3306`) |
| `MYSQL_*` | Initial user, password, database, and root password from `.env` (applied only on first start with an empty volume) |
| `mysql_data` | Named volume mounted at `/var/lib/mysql` |

### Useful commands

```bash
docker compose -f docker-compose.mysql.yaml logs -f mysql
docker exec -it dev-mysql mysql -u "$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"
docker compose -f docker-compose.mysql.yaml ps
```

---

## Per-project databases

Each stack creates one default DB (`POSTGRES_DB` / `MYSQL_DATABASE`). For another project, either:

1. Connect and create a new database:

   ```sql
   -- Postgres
   CREATE DATABASE my_project;

   -- MySQL
   CREATE DATABASE my_project;
   ```

2. Or point the app’s connection string at the default DB and use schemas / table prefixes.

## Prisma + Postgres

Use the Postgres connection string in your app `.env`:

```bash
DATABASE_URL="postgresql://$POSTGRES_USER:$POSTGRES_PASSWORD@localhost:$POSTGRES_PORT/$POSTGRES_DB?schema=public"
```

If you created another DB (for example `my_project`), point Prisma at that DB instead:

```bash
DATABASE_URL="postgresql://$POSTGRES_USER:$POSTGRES_PASSWORD@localhost:$POSTGRES_PORT/my_project?schema=public"
```

Typical Prisma flow:

```bash
npx prisma migrate dev --name init
npx prisma studio
```

If migration commands fail, ensure the Postgres container is running:

```bash
docker compose -f docker-compose.postgres.yaml ps
```

## Changing credentials

`POSTGRES_*` / `MYSQL_*` env vars only apply when that engine’s volume is empty. After the first successful start, editing those values in `.env` will not update the existing database.

To apply new credentials, reset that engine’s volume:

```bash
docker compose -f docker-compose.postgres.yaml down -v
docker compose -f docker-compose.postgres.yaml up -d

# or for MySQL
docker compose -f docker-compose.mysql.yaml down -v
docker compose -f docker-compose.mysql.yaml up -d
```

## Adding another database engine

1. Copy an existing file, e.g. `docker-compose.mysql.yaml` → `docker-compose.mongo.yaml`.
2. Change the image, `container_name`, host port, env vars, and volume name so nothing clashes.
3. Add matching keys to `.env.example` / `.env`.
4. Document the connection details in this README.
5. Start it with:

   ```bash
   docker compose -f docker-compose.<engine>.yaml up -d
   ```

Use this in app `.env` files, ORMs (Prisma, Drizzle, etc.), or GUI clients (TablePlus, pgAdmin, DBeaver, MySQL Workbench).
