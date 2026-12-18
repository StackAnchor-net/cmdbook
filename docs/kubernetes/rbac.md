# RBAC

Roles, role bindings, cluster-wide equivalents, and commands to check exactly what a user or service account can do.

## List and inspect

### List roles in the current namespace

```bash
kubectl get roles
```

### List role bindings in the current namespace

```bash
kubectl get rolebindings
```

### List cluster roles

```bash
kubectl get clusterroles
```

### List cluster role bindings

```bash
kubectl get clusterrolebindings
```

### Show a role's rules

```bash
kubectl describe role <role>
```

### Show a role binding's subjects

```bash
kubectl describe rolebinding <rolebinding>
```

## Create bindings

### Create a role that allows listing and getting pods

```bash
kubectl create role <role> --verb=get,list --resource=pods
```

### Bind a role to a user in the current namespace

```bash
kubectl create rolebinding <rolebinding> --role=<role> --user=<user>
```

### Bind a cluster role to a group

```bash
kubectl create rolebinding <rolebinding> --clusterrole=<clusterrole> --group=<group>
```

### Bind a cluster role to a service account

```bash
kubectl create rolebinding <rolebinding> --clusterrole=<clusterrole> --serviceaccount=<namespace>:<serviceaccount>
```

## Check permissions

### List what the current user can do in the current namespace

```bash
kubectl auth can-i --list
```

### Check a verb against a resource as another user

```bash
kubectl auth can-i <verb> <resource> --as=<user>
```

### Check a verb in a specific namespace

```bash
kubectl auth can-i <verb> <resource> --namespace=<namespace>
```

### Check what a service account can do

```bash
kubectl auth can-i <verb> <resource> --as=system:serviceaccount:<namespace>:<serviceaccount>
```

## Remove

### ⚠ Delete a role binding

```bash
kubectl delete rolebinding <rolebinding>
```

!!! warning "Destructive"
    The binding is removed and the subjects immediately lose the permissions it granted. The role itself remains.

### ⚠ Delete a role

```bash
kubectl delete role <role>
```

!!! warning "Destructive"
    The role and its rules are removed. Any role bindings referencing it stop granting those permissions.

Commands adapted from the [kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/) and [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) by The Kubernetes Authors, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).