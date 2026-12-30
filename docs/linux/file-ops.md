# File operations

Create temporary files, pre-allocate space, copy permissions and clean up leftovers. Examples use GNU tools; `fallocate`, `tar --wildcards` and `find -quit` are GNU/Linux-specific.

### Create a uniquely-named temporary file

```bash
mktemp
```

The file is created with mode 600 and a name that cannot collide with existing files, which makes it safe for scripts running in shared directories like `/tmp`.

### Create a uniquely-named temporary directory

```bash
mktemp -d
```

Created with mode 700, so only its owner can enter it.

### Pre-allocate a file of a given size

```bash
fallocate -l <size> <file>
```

Reserves the blocks immediately, unlike `truncate`, which creates a sparse file. Sizes accept suffixes such as `512M` or `2G`.

### Create a directory with specific permissions

```bash
mkdir -m <mode> <dir>
```

Avoids the `chmod` follow-up and the window in which the directory has default, umask-influenced permissions.

### Copy permissions from another file

```bash
chmod --reference <src> <dst>
```

GNU coreutils. Makes the mode of `<dst>` identical to `<src>`, including setuid and sticky bits.

### Delete a file whose name starts with a dash

```bash
rm -- -<file>
```

`--` ends option parsing so the leading dash is treated as part of the name; `<file>` is the rest of the filename. Alternatively, prefix the path with `./`: `rm ./-<file>`.

### List archive members matching a pattern

```bash
tar -tf <archive.tar> --wildcards "<pattern>"
```

Quote the pattern so the shell does not expand it first. GNU tar only; BSD tar uses different matching syntax.

### Extract only the members matching a pattern

```bash
tar -xf <archive.tar> --wildcards "<pattern>"
```

Everything else in the archive is skipped — useful for pulling a single config file out of a large backup.

### Create a password-protected zip archive

```bash
zip -e <archive.zip> <files>
```

Prompts for the password twice. The encryption is legacy ZipCrypto, which is weak — do not rely on it for sensitive data; use `age` or SOPS instead.

### Make every shell script in a tree executable

```bash
find <dir> -name "*.sh" -exec chmod +x {} \;
```

### Stop a search at the first match

```bash
find <dir> -name "<pattern>" -print -quit
```

`-quit` ends the search as soon as one match is printed, which is much faster than scanning the whole tree when you only need a single path.

### ⚠ Delete all empty files

```bash
find <dir> -type f -size 0 -delete
```

!!! warning
    Permanently deletes every zero-byte file with no confirmation. Some applications keep placeholder files at size 0 on purpose; list the matches first by replacing `-delete` with `-print`.

### ⚠ Delete all empty directories

```bash
find <dir> -type d -empty -delete
```

!!! warning
    Runs depth-first, so removing one empty directory can make its parent empty and delete it in the same pass. Preview the matches with `-print` instead of `-delete` first.

### Show disk usage of every file, excluding a pattern

```bash
du -ah --exclude="<pattern>" <dir>
```

`-a` lists individual files, not just directory totals; `--exclude` skips matching paths. Pipe through `sort -h` to rank the results.