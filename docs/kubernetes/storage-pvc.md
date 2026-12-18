# Storage and PVCs

Persistent volumes, persistent volume claims, storage classes, and commands to inspect capacity and find what is bound where.

## List and inspect

### List storage classes

```bash
kubectl get storageclass
```

### List persistent volume claims in the current namespace

```bash
kubectl get pvc
```

### List persistent volume claims across all namespaces

```bash
kubectl get pvc --all-namespaces
```

### List persistent volumes

```bash
kubectl get pv
```

### List unbound (available) persistent volumes

```bash
kubectl get pv --field-selector=status.phase=Available
```

### Show a claim's events and details

```bash
kubectl describe pvc <pvc>
```

### Show the capacity of a claim

```bash
kubectl get pvc <pvc> -o jsonpath='{.status.capacity.storage}'
```

### Show which claim a persistent volume is bound to

```bash
kubectl get pv <pv> -o jsonpath='{.spec.claimRef.name}'
```

## Create and expand

### Create a claim from a manifest

```bash
kubectl create -f <file.yaml>
```

### Expand a claim in place

```bash
kubectl patch pvc <pvc> -p '{"spec":{"resources":{"requests":{"storage":"<size>"}}}}'
```

!!! info "Expansion support"
    In-place expansion only works when the storage class has `allowVolumeExpansion: true`.

## Remove

### ⚠ Delete a persistent volume claim

```bash
kubectl delete pvc <pvc>
```

!!! warning "Destructive"
    The claim is removed. If the storage class has reclaim policy `Delete`, the underlying persistent volume and all data in it are deleted with it.

### ⚠ Delete a persistent volume

```bash
kubectl delete pv <pv>
```

!!! warning "Destructive"
    The volume object is removed and, with reclaim policy `Delete`, the backing storage and its data are destroyed. Bindings to claims are broken.

Commands adapted from the [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) by The Kubernetes Authors, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).