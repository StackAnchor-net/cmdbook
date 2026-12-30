# Text processing

Search and transform text with grep, sed, sort, tail/head and jq. Examples use GNU tools. BSD/macOS differs mainly in `sed -i` and a few `grep` flags.

### Search recursively for a string with line numbers

```bash
grep -rn "<text>" <dir>
```

### Replace text in place in a file

```bash
sed -i 's/<old>/<new>/g' <file>
```

GNU sed. On macOS/BSD, `-i` requires a backup suffix argument: `sed -i '' 's/<old>/<new>/g' <file>`. To work on both, use `sed -i.bak ...` and delete the `.bak` file afterwards.

### Count occurrences of each distinct line, most frequent first

```bash
sort <file> | uniq -c | sort -rn
```

### Pretty-print JSON

```bash
jq . <file.json>
```

### Show lines of context around matches

```bash
grep -C3 "<pattern>" <file>
```

`-C3` prints 3 lines before and after each match. Use `-A<n>` for lines after only, `-B<n>` for lines before only.

### Print the lines that do NOT match

```bash
grep -v "<pattern>" <file>
```

The inverse of `grep`: every line without a match is printed. Commonly piped to strip comments or empty lines, e.g. `grep -v '^#' <file>`.

### Match many patterns from a file

```bash
grep -f <patterns-file> <file>
```

Each line of `<patterns-file>` is one pattern. Replaces long chains of `-e` options.

### Replace text across many files in place

```bash
grep -rl '<old>' --include="*.sh" . | xargs sed -i 's/<old>/<new>/g'
```

`--include` limits the search to files matching the glob. Uses GNU sed; see the `sed -i` note above for the macOS/BSD form.

### Search inside a gzip-compressed file

```bash
zgrep "<pattern>" <file.gz>
```

Searches compressed files without extracting them. Siblings: `zcat`, `zless`, `zdiff`.

### Follow two or more files at once

```bash
tail -f <file1> <file2>
```

When more than one file is given, `tail` prints a `==> file <==` header before each file's new lines.

### Follow a log only until a process exits

```bash
tail -f --pid=<pid> <logfile>
```

`tail` exits as soon as the process with `<pid>` is gone. Get the PID from `pgrep <process>` first; `--pid` accepts a single PID.

### Poll a log at a fixed interval

```bash
tail -f -s <secs> <logfile>
```

Re-checks the file every `<secs>` seconds instead of relying on inotify. Useful on NFS or sshfs mounts where change notifications do not fire.

### Print everything except the last lines of a file

```bash
head -n -<lines> <file>
```

The inverse of `tail -n +<lines>`: prints all but the final `<lines>` lines. GNU only; BSD `head` does not accept negative counts.

### Sort lines and drop duplicates

```bash
sort -u <file>
```

`-u` is equivalent to `sort | uniq` but faster. Use `LC_ALL=C sort -u` for plain byte order.
