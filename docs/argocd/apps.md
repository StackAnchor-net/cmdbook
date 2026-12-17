# Applications

Create, list and manage Argo CD applications with the `argocd` CLI. Log in first with `argocd login <server>` (for example `argocd.example.com`); most commands below talk to the control plane over gRPC. Add `-n <namespace>` where noted to target an Argo CD installation outside the `argocd` namespace.

## Listing and viewing applications

### List all applications

```bash
argocd app list
```

Add `-o wide` for more columns, or `-o json` for machine-readable output.

### Show an application with its full spec and status

```bash
argocd app get <app>
```

The output includes the sync policy, health status, and the resources managed by the application.

### List applications in a specific project

```bash
argocd app list --project <project>
```

### Show only the sync status of every application

```bash
argocd app list -o custom-columns='NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status'
```

## Creating and updating applications

### Create an application from a local manifest

```bash
argocd app create <app> --repo <repo-url> --path <path> --dest-server <server-url> --dest-namespace <namespace>
```

Use `--revision <ref>` to pin a branch, tag or commit. The `--upsert` flag updates an existing application instead of failing.

### Update the target revision of an application

```bash
argocd app set <app> --revision <ref>
```

This only changes the desired state; run a sync to apply it.

### Point an application at a different destination namespace

```bash
argocd app set <app> --dest-namespace <namespace>
```

## Syncing

### Sync an application and wait for it to finish

```bash
argocd app sync <app> --wait
```

Without `--wait` the command returns as soon as the sync starts. Add `--prune` to delete resources that are no longer in Git.

### Dry-run a sync to see what would change

```bash
argocd app sync <app> --dry-run
```

No changes are applied; the output shows the planned operations.

### Refresh the application from its Git source

```bash
argocd app get <app> --refresh
```

Forces a comparison between the live state and the target in Git, updating the sync status shown by `app list`.

## Deleting applications

### ⚠ Delete an application and its managed resources

```bash
argocd app delete <app>
```

!!! warning
    By default this deletes both the Application object and every Kubernetes resource it manages, including data in PersistentVolumes whose reclaim policy is `Delete`. Use `--cascade=false` to keep the managed resources and orphan them instead.

### Delete only the Application object, keeping managed resources

```bash
argocd app delete <app> --cascade=false
```

The resources stay running in the cluster but are no longer tracked or synced by Argo CD.

Commands adapted from the [Argo CD user guide](https://argo-cd.readthedocs.io/) by Argoproj contributors, used under its Apache 2.0 license terms.