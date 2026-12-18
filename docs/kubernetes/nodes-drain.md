# Nodes and draining

Inspect node capacity, cordon and drain nodes for maintenance, and take a node out of the cluster.

## Inspect

### List nodes

```bash
kubectl get nodes
```

### List nodes with more detail

```bash
kubectl get nodes -o wide
```

### Show node capacity

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,CPU:.status.capacity.cpu,MEMORY:.status.capacity.memory,PODS:.status.capacity.pods'
```

### Show recent events for a node

```bash
kubectl get events --field-selector involvedObject.name=<node>
```

## Cordon and drain

### Cordon a node so no new pods are scheduled on it

```bash
kubectl cordon <node> --dry-run=server
```

!!! info "Dry run"
    Drop `--dry-run=server` to actually cordon. Server-side dry run reports whether the API accepts the change without applying it.

### Drain a node, keeping daemon sets running

```bash
kubectl drain <node> --ignore-daemonsets
```

### Drain a node, also removing local data

```bash
kubectl drain <node> --force --ignore-daemonsets --delete-emptydir-data
```

### Drain with a longer pod grace period

```bash
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --grace-period=<seconds>
```

### Drain with a timeout

```bash
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=<duration>
```

### Uncordon a node by clearing the unschedulable flag

```bash
kubectl patch node <node> -p '{"spec":{"unschedulable":false}}'
```

## Remove

### ⚠ Delete a node from the cluster

```bash
kubectl delete node <node>
```

!!! warning "Destructive"
    The node object is removed from the API and its pods are rescheduled. If the kubelet is still running on the machine it can re-register itself; the underlying machine is not powered off or cleaned up.

Commands adapted from the [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) by The Kubernetes Authors, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).