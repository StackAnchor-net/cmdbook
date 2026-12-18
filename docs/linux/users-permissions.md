# Users and permissions

Inspect users and groups, run commands as other users, change ownership and modes, and read effective permissions.

## Inspect users and groups

### Show the current user's identity

```bash
id
```

### Show a user's identity

```bash
id <user>
```

### Show a user's groups

```bash
groups <user>
```

### Show the passwd entry for a user

```bash
getent passwd <user>
```

### Show the members of a group

```bash
getent group <group>
```

## Run as another user

### List what the current user may run with sudo

```bash
sudo -l
```

### Run a single command as another user

```bash
sudo -u <user> <command>
```

### Add a user to an extra group

```bash
sudo usermod -aG <group> <user>
```

## Permissions

### Show effective permissions of a file

```bash
stat -c '%A %U %G %n' <file>
```

### Show a directory's own permissions

```bash
ls -ld <dir>
```

### Change a file's mode

```bash
chmod <mode> <file>
```

### Change a file's owner and group

```bash
chown <user>:<group> <file>
```

### Change ownership recursively

```bash
sudo chown -R <user>:<group> <dir>
```

### ⚠ Make a path world-writable

```bash
sudo chmod -R 777 <dir>
```

!!! warning
    Removes all access restrictions on the tree: every local user and process can read, write and execute everything under it. Never do this on anything but a throwaway directory.

### ⚠ Delete a user

```bash
sudo userdel <user>
```

!!! warning
    Removes the account and its crontabs and mail spool; files the user owned elsewhere on disk are left behind and become orphaned.