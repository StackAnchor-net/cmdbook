# Diagnostics

Check tunnel state, traffic counters and connectivity problems for a WireGuard interface.

## Tunnel state

### Show the full interface status

```bash
sudo wg show <interface>
```

The `latest handshake` line is the key health signal: recent means the tunnel works, `never` means the peer is unreachable or misconfigured.

### Check when each peer last handshaked in human-readable form

```bash
watch -n 5 "wg show <interface> latest-handshakes"
```

Compare the epoch value with the current time to see the age of each handshake.

### Show transferred bytes per peer

```bash
sudo wg show <interface> transfer
```

Zero transfer with a recent handshake usually means the `AllowedIPs` on one side do not match the other side.

## Interface and routing

### Check that the tunnel interface exists and is up

```bash
ip addr show <interface>
```

### Show the routes installed by the tunnel

```bash
ip route show dev <interface>
```

### Show the full routing table

```bash
ip route show table all
```

### Check which process listens on the WireGuard port

```bash
sudo ss -ulnp | grep :<port>
```

WireGuard uses UDP; the listening socket exists only while the interface is up.

## Connectivity checks

### Test UDP reachability to the peer's endpoint

```bash
nc -vzu <host> <port>
```

UDP "tests" are unreliable — no reply does not prove the port is closed, since WireGuard stays silent for packets it cannot decrypt.

### Capture tunnel traffic on the physical interface

```bash
sudo tcpdump -ni <physical-interface> udp port <port>
```

Outgoing packets with no reply point to a firewall or NAT problem on the path to the peer.

### Check the kernel logs for WireGuard messages

```bash
sudo journalctl -k --since "10 minutes ago" | grep -i wireguard
```

### Restart the interface

```bash
sudo wg-quick down <interface> && sudo wg-quick up <interface>
```

Useful after editing `<interface>.conf`; `wg-quick` re-reads the file and rebuilds keys, peers and routes.