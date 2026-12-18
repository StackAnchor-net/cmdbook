# journalctl

Query the systemd journal: filter by unit, boot, priority and time, and manage log disk usage.

## Browse

### Show the whole journal

```bash
journalctl
```

### Show the journal from the end with explanatory messages

```bash
journalctl -xe
```

### Follow new entries

```bash
journalctl -f
```

### Show logs from the current boot

```bash
journalctl -b
```

### Show logs from the previous boot

```bash
journalctl -b -1
```

### List recorded boots

```bash
journalctl --list-boots
```

## Filter

### Show kernel messages

```bash
journalctl -k
```

### Show entries of priority err and above

```bash
journalctl -p err
```

### Show entries for a time window

```bash
journalctl --since "<start-time>" --until "<end-time>"
```

### Show the last entries of a unit

```bash
journalctl -u <service> -n <lines>
```

### Show logs for a specific process ID

```bash
journalctl _PID=<pid>
```

### Show entries as JSON

```bash
journalctl -o json -u <service> -n <lines>
```

## Manage

### Show how much disk the journal uses

```bash
journalctl --disk-usage
```

### Vacuum journals older than a time span

```bash
sudo journalctl --vacuum-time=<duration>
```

!!! warning
    Permanently deletes journal files older than the given span (for example `2 weeks`), freeing disk space.