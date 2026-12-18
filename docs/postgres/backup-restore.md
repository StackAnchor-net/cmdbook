# Backup & restore

Dump and restore databases with `pg_dump`, `pg_dumpall` and `pg_restore`.

## Backing up

### Dump a database to a plain SQL file

```bash
pg_dump -h <host> -U <user> -d <database> -f <backup.sql>
```

### Dump a database in the compressed custom format

```bash
pg_dump -Fc -d <database> -f <backup.dump>
```

The custom format is compressed and can be restored selectively with `pg_restore`.

### Dump one table only

```bash
pg_dump -t <table> -d <database> -f <table.sql>
```

### Dump the schema without data

```bash
pg_dump -s -d <database> -f <schema.sql>
```

### Dump the data without the schema

```bash
pg_dump --data-only -d <database> -f <data.sql>
```

### Dump a database to compressed stdout

```bash
pg_dump -d <database> | gzip > <backup.sql.gz>
```

### Dump a database with a dated filename

```bash
pg_dump -d <database> | gzip > "<database>-$(date +%F).sql.gz"
```

### Dump the whole cluster with roles and tablespaces

```bash
pg_dumpall -h <host> -U <user> -f <cluster.sql>
```

## Restoring

### Restore a plain SQL dump into a database

```bash
psql -d <database> -f <backup.sql>
```

### Restore a compressed SQL dump

```bash
gunzip -c <backup.sql.gz> | psql -d <database>
```

### Restore a custom-format dump

```bash
pg_restore -d <database> <backup.dump>
```

### Restore selected tables from a custom-format dump

```bash
pg_restore -d <database> -t <table> <backup.dump>
```

### ⚠ Replace a database with a dump

```bash
psql -d postgres -c "DROP DATABASE <database>" && psql -d postgres -c "CREATE DATABASE <database>" && psql -d <database> -f <backup.sql>
```

!!! warning
    The existing database and all of its data are dropped and replaced by the dump. Other sessions connected to it block or are killed by the `DROP DATABASE`.

### Restore a whole-cluster dump

```bash
psql -h <host> -U <user> -d postgres -f <cluster.sql>
```

`pg_dumpall` output re-creates global objects such as roles, so run it against a cluster you are prepared to rebuild.