# Servers

Manage Nova instances with the OpenStack client: list and create servers, reach the
console, and wire up flavors, keypairs, security groups and floating IPs.

## Server lifecycle

### List servers in your projects

```bash
openstack server list
```

### List servers across all projects

```bash
openstack server list --all-projects
```

Requires an administrator account.

### Show the details of a server

```bash
openstack server show <server>
```

### Create a server from an image and flavor

```bash
openstack server create <server> --flavor <flavor> --image <image> --network <network>
```

### Show the VNC console URL of a server

```bash
openstack console url show <server>
```

### Stop a server

```bash
openstack server stop <server>
```

### Start a stopped server

```bash
openstack server start <server>
```

### Reboot a server

```bash
openstack server reboot --hard <server>
```

Drop `--hard` for a graceful ACPI shutdown first.

### ⚠ Delete a server

```bash
openstack server delete <server>
```

!!! warning "Destructive"
    The instance and its local disk are destroyed. Attached volumes and floating IPs
    survive but become unattached.

## Flavors and keypairs

### List the available flavors

```bash
openstack flavor list
```

### Create a keypair and save the private key

```bash
openstack keypair create <keypair> > <keypair>.pem
```

The private key is printed once; keep it with `chmod 600 <keypair>.pem`.

## Security groups

### List security groups

```bash
openstack security group list
```

### Allow SSH into a security group

```bash
openstack security group rule create <security-group> --protocol tcp --dst-port 22
```

Without `--remote-ip` the rule allows `0.0.0.0/0`.

## Floating IPs

### Allocate a floating IP and attach it to a server

```bash
openstack floating ip create <external-network>
openstack server add floating ip <server> <floating-ip>
```

The first command picks an address from the external network's pool; use the
returned address in the second command.