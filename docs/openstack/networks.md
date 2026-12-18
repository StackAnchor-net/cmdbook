# Networks

Inspect and build Neutron networks, subnets, ports and routers with the
OpenStack client.

## Networks and subnets

### List networks

```bash
openstack network list
```

### Show the details of a network

```bash
openstack network show <network>
```

### Create a provider network

```bash
openstack network create <network> --provider-network-type vlan --provider-segment <segment>
```

Use `--provider-network-type flat` or `vxlan` for other provider setups; leave both
options out for a tenant network.

### List subnets

```bash
openstack subnet list
```

### Create a subnet

```bash
openstack subnet create <subnet> --network <network> --subnet-range 192.0.2.0/24 --dhcp
```

## Ports

### List the ports on a network

```bash
openstack port list --network <network>
```

### Show the details of a port

```bash
openstack port show <port>
```

## Routers

### List routers

```bash
openstack router list
```

### Create a router

```bash
openstack router create <router>
```

### Attach a subnet to a router

```bash
openstack router add subnet <router> <subnet>
```

### Set the external gateway of a router

```bash
openstack router set <router> --gateway <external-network>
```

### ⚠ Delete a router

```bash
openstack router delete <router>
```

!!! warning "Destructive"
    The router and all of its interfaces are removed, cutting off external
    connectivity for every subnet attached to it.