# Inspect

Connect to a database and inspect schemas, sizes and server settings with `psql`.

## Connecting

### Connect to a database

```bash
psql -h <host> -U <user> -d <database>
```

Without `-h` the connection goes to the local socket. Add `-p <port>` for a non-default port and `-W` to force a password prompt.

### Connect with a connection URI

```bash
psql "postgresql://<user>@<host>:<port>/<database>"
```

### Run a single query and exit

```bash
psql -h <host> -U <user> -d <database> -c "<query>"
```

## Server information

### Show the PostgreSQL server version

```bash
psql -d <database> -c "SELECT version();"
```

### List all databases

```bash
psql -d <database> -c "\l"
```

### Show server configuration settings

```bash
psql -d <database> -c "SHOW all;"
```

### Show one configuration setting

```bash
psql -d <database> -c "SHOW shared_buffers;"
```

### Show the current user and database

```bash
psql -d <database> -c "SELECT current_user, current_database();"
```

## Schemas and tables

### List all tables in the current database

```bash
psql -d <database> -c "\dt"
```

### Describe a table's columns and constraints

```bash
psql -d <database> -c "\d <table>"
```

### Show a table's definition including storage details

```bash
psql -d <database> -c "\d+ <table>"
```

### List all roles in the cluster

```bash
psql -d <database> -c "\du"
```

## Sizes

### Show the size of the current database

```bash
psql -d <database> -c "SELECT pg_size_pretty(pg_database_size(current_database()));"
```

### Show the total size of a table including indexes

```bash
psql -d <database> -c "SELECT pg_size_pretty(pg_total_relation_size('<table>'));"
```

### List the ten largest tables

```bash
psql -d <database> -c "SELECT relname, pg_size_pretty(pg_total_relation_size(relid)) AS size FROM pg_catalog.pg_statio_user_tables ORDER BY pg_total_relation_size(relid) DESC LIMIT 10;"
```