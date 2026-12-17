# Debugging

Diagnose why an Argo CD application is out of sync, unhealthy or failing to deploy. Most problems show up in the application's conditions, events and resource health; the commands below dig into each layer.

## Application status

### Show why an application is not healthy

```bash
argocd app get <app> --show-params
```

Look at the `Health` and `Sync` sections: a `Missing`, `Unknown` or `Degraded` health status names the resource that is failing, and the conditions block explains sync errors.

### List recent events for an application

```bash
argocd app events <app>
```

Events come from the Argo CD control plane and record sync starts, failures and health transitions. Add `--since 1h` to limit the time range.

### Show the conditions attached to an application

```bash
kubectl get application <app> -n <namespace> -o jsonpath='{.status.conditions}'
```

Conditions carry machine-readable error messages (for example a failed hook or a missing source) that `argocd app get` may truncate.

## Resource-level problems

### Show the health of every resource in an application

```bash
kubectl get applications.argoproj.io <app> -n <namespace> -o jsonpath='{range .status.resources[*]}{.kind}/{.name}: {.health.status}{"\n"}{end}'
```

This lists each managed resource with its health status, so you can spot which one is `Missing` or `Degraded`.

### Describe a failing resource managed by the application

```bash
kubectl describe <kind> <name> -n <namespace>
```

The events section at the bottom usually explains why a pod cannot start, an image pull failed, or a PVC could not bind.

### Show the logs of a container in a failing pod

```bash
kubectl logs <pod> -n <namespace> --tail=100
```

Add `-f` to follow, and `-c <container>` when the pod has several containers.

## Sync and source problems

### Compare live state with Git without applying anything

```bash
argocd app diff <app> --refresh
```

`--refresh` re-fetches from Git first. Exit code 1 means differences exist. Add `--local <dir>` to diff against a local checkout instead of the remote repository.

### Test access to the Git repository from the control plane

```bash
argocd repo list
```

A repository showing `Successful` verification means Argo CD can reach it; an error here usually explains why syncs fail with connection or authentication problems.

### Re-run the repository connection test

```bash
argocd repo add <repo-url> --upsert --insecure-ignore-host-key
```

!!! warning
    `--insecure-ignore-host-key` disables SSH host key verification for this repository, which exposes the connection to man-in-the-middle attacks. Use it only for testing against a trusted network, and remove the flag in production.

## Control plane logs

### Stream the logs of the Argo CD application controller

```bash
kubectl logs -n <namespace> deploy/argocd-application-controller -f
```

Filter with `grep <app>` to follow one application. The controller is where sync operations, hooks and resource health updates are logged.

### Stream the logs of the Argo CD API server

```bash
kubectl logs -n <namespace> deploy/argocd-server -f
```

Useful when the CLI or UI returns errors: the server logs the gRPC calls behind them.

Commands adapted from the [Argo CD user guide](https://argo-cd.readthedocs.io/) by Argoproj contributors, used under its Apache 2.0 license terms.