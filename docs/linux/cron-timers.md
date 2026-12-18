# Cron and timers

Manage user crontabs, system cron directories, and systemd timers — the modern replacement for cron jobs.

## Crontabs

### List the current user's crontab

```bash
crontab -l
```

### Edit the current user's crontab

```bash
crontab -e
```

### List another user's crontab

```bash
crontab -l -u <user>
```

### Show system-wide cron configuration

```bash
grep -v '^#' /etc/crontab
```

### List drop-in cron jobs

```bash
ls /etc/cron.d/
```

### ⚠ Remove the current user's crontab

```bash
crontab -r
```

!!! warning
    Deletes every scheduled job for the current user in one step, with no confirmation. There is no undo; recreate them from `crontab -l` output saved beforehand.

## Systemd timers

### List active timers with their next run

```bash
systemctl list-timers
```

### List all timers, including inactive ones

```bash
systemctl list-timers --all
```

### Show a timer's status and last/next trigger

```bash
systemctl status <timer>
```

### Start a timer immediately

```bash
sudo systemctl start <timer>
```

### Reload unit files after editing a timer

```bash
sudo systemctl daemon-reload
```

### Create a timer unit

```bash
sudo tee /etc/systemd/system/<name>.timer <<'EOF'
[Timer]
OnCalendar=<schedule>
Persistent=true

[Install]
WantedBy=timers.target
EOF
```

### Check when a schedule expression next fires

```bash
systemd-analyze calendar <schedule>
```