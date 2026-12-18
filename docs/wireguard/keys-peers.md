# Keys & peers

Generate keys, inspect the configuration and add peers with `wg` and `wg-quick`.

## Generating keys

### Generate a private key

```bash
wg genkey
```

### Derive the public key from a private key

```bash
wg pubkey < <private-key-file>
```

### Generate a key pair into files

```bash
wg genkey | tee <server-private.key> | wg pubkey > <server-public.key>
```

### Generate a pre-shared key

```bash
wg genpsk
```

A pre-shared key adds an extra symmetric layer on top of the key exchange for a specific peer.

## Inspecting the interface

### Show the current interface configuration

```bash
sudo wg show
```

### Show only the public key of the interface

```bash
sudo wg show <interface> public-key
```

### Show the latest handshake of every peer

```bash
sudo wg show <interface> latest-handshakes
```

### Show the allowed IPs of every peer

```bash
sudo wg show <interface> allowed-ips
```

### Show the interface configuration file

```bash
cat /etc/wireguard/<interface>.conf
```

## Adding and removing peers

### Add a peer to a running interface

```bash
sudo wg add peer <public-key> allowed-ips <peer-ip>/32 endpoint:<host>:<port>
```

Changes made with `wg` live until the interface is reconfigured; keep `<interface>.conf` in sync.

### Remove a peer from a running interface

```bash
sudo wg set <interface> peer <public-key> remove
```

### Point a peer at a new endpoint

```bash
sudo wg set <interface> peer <public-key> endpoint <host>:<port>
```

### Bring the interface up

```bash
sudo wg-quick up <interface>
```

### Bring the interface down

```bash
sudo wg-quick down <interface>
```