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

## Passwords and sessions

### Lock a user's password

```bash
sudo usermod -L <user>
```

Prefixes the password hash with `!` so no password can authenticate. Unlock with `sudo usermod -U <user>`. SSH key logins are unaffected.

### Enforce a password aging policy

```bash
sudo chage -m 7 -M 90 -W 14 -I 7 <user>
```

Requires a change every 7-90 days, warns 14 days before expiry, and locks the account 7 days after expiry. Inspect the current policy with `sudo chage -l <user>`.

### Force a password change at next login

```bash
sudo chage -d 0 <user>
```

Marks the password as expired, so the user must set a new one at next login. Useful after resetting a forgotten password.

### Show a user's login history

```bash
last <user>
```

Reads `/var/log/wtmp`. Limit output with `-n <count>`; use `last reboot` for system boot history.

### Show when the system last booted

```bash
who -b
```

`uptime -s` gives the same information.

## Permissions

### Show effective permissions of a file

```bash
stat -c '%A %U %G %n' <file>
```

### Show a file's access control list

```bash
getfacl <file>
```

Shows the extended ACL entries beyond the owner/group/other bits set by `chmod`. Modify them with `setfacl -m`.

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