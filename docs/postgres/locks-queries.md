# Locks & queries

Find running, blocking and idle queries with `pg_stat_activity`, and inspect or break locks.

## Running queries

### List all active queries with their duration

```bash
psql -d <database> -c "SELECT pid, state, now() - query_start AS duration, left(query, 60) AS query FROM pg_stat_activity WHERE state <> 'idle' ORDER BY query_start;"
```

### Find queries running longer than five minutes

```bash
psql -d <database> -c "SELECT pid, state, now() - query_start AS duration, left(query, 60) AS query FROM pg_stat_activity WHERE state <> 'idle' AND query_start < now() - interval '5 minutes';"
```

### Find sessions idle inside a transaction

```bash
psql -d <database> -c "SELECT pid, now() - state_change AS idle_for, left(query, 60) FROM pg_stat_activity WHERE state = 'idle in transaction';"
```

Long-running `idle in transaction` sessions hold locks and block vacuum.

### Show the queries of one database only

```bash
psql -d <database> -c "SELECT count(*) AS total, count(*) FILTER (WHERE state = 'active') AS active FROM pg_stat_activity WHERE datname = current_database();"
```

## Locks and blocking

### List which queries are blocking other queries

```bash
psql -d <database> -c "SELECT blocked.pid AS blocked_pid, blocking.pid AS blocking_pid, left(blocked.query, 40) AS blocked_query FROM pg_stat_activity blocked JOIN pg_stat_activity blocking ON blocking.pid = ANY(pg_blocking_pids(blocked.pid));"
```

### Show locks held on a table

```bash
psql -d <database> -c "SELECT l.pid, l.mode, l.granted, a.state, left(a.query, 40) FROM pg_locks l JOIN pg_stat_activity a USING (pid) WHERE l.relation = '<table>'::regclass;"
```

### List lock requests waiting for other transactions

```bash
psql -d <database> -c "SELECT l.pid, l.locktype, l.relation::regclass, l.mode FROM pg_locks l WHERE NOT l.granted;"
```

### Show relations most often locked

```bash
psql -d <database> -c "SELECT c.relname, l.mode, count(*) FROM pg_locks l JOIN pg_class c ON c.oid = l.relation GROUP BY c.relname, l.mode ORDER BY count(*) DESC LIMIT 10;"
```

## Killing queries

### ⚠ Terminate one backend by its PID

```bash
psql -d <database> -c "SELECT pg_terminate_backend(<pid>);"
```

!!! warning
    The session is disconnected and its current transaction is rolled back; any work the backend had not committed is lost.

### ⚠ Terminate every session idle in a transaction

```bash
psql -d <database> -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle in transaction' AND state_change < now() - interval '10 minutes';"
```

!!! warning
    Every session matching the filter is disconnected and its open transaction rolled back; uncommitted work is lost. Adjust the interval before running to protect recent sessions.

### ⚠ Terminate all other connections to a database

```bash
psql -d <database> -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = '<database>' AND pid <> pg_backend_pid();"
```

!!! warning
    Every other session connected to the database is disconnected and its transactions rolled back. Use only for maintenance such as a `DROP DATABASE` that is blocked by other connections.