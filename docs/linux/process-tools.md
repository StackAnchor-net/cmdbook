# Process tools

Snapshots, process trees, terminals and zombie cleanup, beyond the basics on the Processes page. GNU procps and psmisc on Linux; on macOS/BSD use `top -l 1` instead of `top -b -n 1`, and note that `ps --forest` and `fuser -k` are Linux-specific.

### Take a one-shot snapshot of system and process activity

```bash
top -b -n 1
```

`-b` runs in batch mode and `-n 1` exits after a single iteration, so the output can be piped or saved. The summary block is at the top; pipe through `head -n 20` to see load, memory and the busiest processes.

### Show the process hierarchy as an indented tree

```bash
ps -AH --forest -o pid,ppid,user,%cpu,%mem,cmd
```

Pipe through `less -R` to page through it. GNU procps only; BSD `ps` has no `--forest`, use `pstree` below instead.

### Get the PIDs of a running program

```bash
pidof <name>
```

Prints every matching PID on one line. Unlike `pgrep`, it matches the exact program name rather than a pattern.

### Get the name of a process from its PID

```bash
ps -q <pid> -o comm=
```

The trailing `=` in `comm=` suppresses the column header, leaving just the command name; use `args=` for the full command line. `-q` keeps `ps` quiet even if the PID no longer exists.

### List PIDs selected by exact command name

```bash
ps -C <name> -o pid=
```

Add other fields to the `-o` list, for example `-o pid,etime` to also see how long each process has been running.

### List the processes attached to a terminal

```bash
pgrep -t pts/<n>
```

Run `tty` to see your current terminal, then drop the `/dev/` prefix: `/dev/pts/3` becomes `pts/3`.

### Draw the process tree

```bash
pstree
```

From the `psmisc` package. Add `-p` to show PIDs, `-u` to show the owning user, or `-c` to collapse identical child processes onto one line.

### Find zombie processes

```bash
ps -A -ostat,pid,ppid | grep -e '[zZ]'
```

A state of `Z` means the process has exited but its parent never read its exit status. Zombies hold a PID slot but consume no CPU or memory.

### Nudge a parent process to reap its zombies

```bash
kill -s SIGCHLD <parent-pid>
```

SIGCHLD prompts the parent to `wait()` for its exited children. If the zombies persist, the parent is leaking them; the usual fix is to restart it (`kill <parent-pid>`, escalating to `kill -9 <parent-pid>` if it ignores SIGTERM).

### ⚠ Kill every process touching a port

```bash
fuser -k <port>/tcp
```

!!! warning
    Sends SIGKILL to every process with the port open — no confirmation and no graceful shutdown, and it can hit processes you did not intend. Find the listener first with `lsof -nP -iTCP:<port> -sTCP:LISTEN` and kill that specific PID instead.