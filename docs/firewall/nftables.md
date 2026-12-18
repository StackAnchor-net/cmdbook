# nftables

Inspect, build and tear down rulesets with `nft`. Modern nftables replaces iptables on Debian, Ubuntu, Fedora and RHEL; everything runs under `sudo`.

## Inspecting the ruleset

### List the entire ruleset

```bash
sudo nft list ruleset
```

### List one table

```bash
sudo nft list table inet filter
```

### List one chain with its handles

```bash
sudo nft -s list chain inet filter input
```

`-s` prints rule handles, which `delete rule` needs.

### Watch the kernel's netfilter events live

```bash
sudo nft monitor
```

## Building a basic ruleset

### Create a table and a hooked input chain

```bash
nft add table inet filter
nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
```

### Allow established and related connections

```bash
sudo nft add rule inet filter input ct state established,related accept
```

### Allow new SSH connections

```bash
sudo nft add rule inet filter input tcp dport 22 ct state new accept
```

### Allow a port from a subnet

```bash
sudo nft add rule inet filter input ip saddr 203.0.113.0/24 tcp dport 5432 accept
```

### Drop and log packets that hit the chain end

```bash
sudo nft add rule inet filter input log prefix '"nftables-drop: " ' drop
```

### Load a ruleset from a file

```bash
sudo nft -f <file.nft>
```

### Syntax-check a ruleset file without applying it

```bash
sudo nft -c -f <file.nft>
```

## Forwarding a port with NAT

### Add a DNAT rule forwarding a port to an internal host

```bash
nft add table ip nat
nft add chain ip nat prerouting '{ type nat hook prerouting priority dstnat; }'
nft add rule ip nat prerouting tcp dport <port> dnat to 192.0.2.10:<port>
```

## Removing rules and tables

### ⚠ Delete a rule by handle

```bash
sudo nft delete rule inet filter input handle <handle>
```

!!! warning
    The rule is removed and traffic it allowed is dropped again for new connections, which can cut off the service or your SSH access if that rule carried it.

### ⚠ Flush all rules in a chain

```bash
sudo nft flush chain inet filter input
```

!!! warning
    Every rule in the chain is deleted; with a drop policy the chain now drops everything, so remote access ends unless the policy is allow.

### ⚠ Delete a table and all its rules

```bash
sudo nft delete table inet filter
```

!!! warning
    The table, its chains and every rule inside it are removed and the kernel falls back to its default behaviour, leaving all traffic unfiltered.