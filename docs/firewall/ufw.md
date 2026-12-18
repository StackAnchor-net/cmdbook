# ufw

Manage the Uncomplicated Firewall on Ubuntu and Debian. All commands need `sudo`; the active ruleset is what you can see with `sudo ufw status verbose`.

## Enabling and status

### Enable the firewall

```bash
sudo ufw enable
```

Make sure an `allow` rule for SSH exists first, or you can lock yourself out when the command runs over SSH.

### Show status with defaults and logging

```bash
sudo ufw status verbose
```

### Show rules with their numbers

```bash
sudo ufw status numbered
```

Numbered rules are needed when deleting a rule by index instead of by specification.

## Defaults and basic rules

### Set the default incoming policy to deny

```bash
sudo ufw default deny incoming
```

### Allow SSH

```bash
sudo ufw allow OpenSSH
```

### Allow HTTP and HTTPS

```bash
sudo ufw allow 80,443/tcp
```

### Allow a port only from one subnet

```bash
sudo ufw allow from 203.0.113.0/24 to any port 5432 proto tcp
```

### Allow traffic by application profile

```bash
sudo ufw allow <app-profile-name>
```

List available profiles with `sudo ufw app list`.

### Rate-limit new SSH connections

```bash
sudo ufw limit 22/tcp
```

`limit` allows a connection only if the same host has not made six connections in the last 30 seconds, which slows brute-force attempts.

## Logging and reload

### Turn logging on

```bash
sudo ufw logging on
```

Denied packets are logged to the kernel log; set the level with `sudo ufw logging low`, `medium` or `high`.

### Reload the firewall after editing its files

```bash
sudo ufw reload
```

## Removing rules and disabling

### ⚠ Delete a rule by number

```bash
sudo ufw delete <rule-number>
```

!!! warning
    The rule is removed and the traffic it allowed is blocked again for new connections, which can cut off the service or your own SSH access if that rule carried it. Get the number from `sudo ufw status numbered` first.

### ⚠ Delete a rule by specification

```bash
sudo ufw delete allow 80/tcp
```

!!! warning
    The rule is removed and the traffic it allowed is blocked again for new connections.

### ⚠ Disable the firewall

```bash
sudo ufw disable
```

!!! warning
    The firewall is switched off entirely and every port becomes reachable; rules are kept but no longer enforced until it is enabled again.

### ⚠ Reset the firewall to defaults

```bash
sudo ufw --force reset
```

!!! warning
    All rules and logging settings are deleted and the default policies return to allow-outgoing, deny-incoming; the firewall ends up disabled, leaving every port reachable.