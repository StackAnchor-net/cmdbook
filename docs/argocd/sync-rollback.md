# Sync and rollback

Control how Argo CD applies Git state to the cluster, and roll applications back to earlier revisions. Sync policies decide when changes are applied; rollbacks move an application to a previous target in Git or to a previous sync result.

## Sync operations

### Sync an application immediately

```bash
argocd app sync <app>
```

Add `--prune` to delete resources removed from Git, and `--wait` to block until the sync completes.

### Sync with a specific revision override

```bash
argocd app sync <app> --revision <ref>
```

Applies the state at `<ref>` (a branch, tag or commit SHA) without changing the application's configured target. The override lasts until the next sync that uses the default revision.

### Enable auto-sync with pruning

```bash
argocd app set <app> --sync-policy automated --auto-prune --self-heal
```

`--self-heal` reverts manual changes to managed resources; `--auto-prune` deletes resources that disappear from Git. Use `--sync-policy none` to turn auto-sync off again.

### Set a sync window that restricts when syncs may run

```bash
argocd app set <app> --sync-window "<schedule> <duration> ."
```

The schedule uses cron syntax in UTC; the duration is like `2h` or `30m`. A trailing `-` before the duration (for example `. -2h`) blocks syncs during that window instead of allowing them. See the [Argo CD docs on sync windows](https://argo-cd.readthedocs.io/en/stable/user-guide/managing_apps/#sync-windows) for details.

### Force a sync even when resources are out of sync with their live state

```bash
argocd app sync <app> --force
```

!!! warning
    `--force` deletes and recreates resources instead of applying changes in place. Anything stored only in the running resource — such as data written into an emptyDir volume or a database sidecar's state — is lost.

## Rollback

### List the sync history of an application

```bash
argocd app history <app>
```

Each row shows the ID, revision and timestamp of a past sync. The IDs are what `app rollback` expects.

### Roll back to the previous sync

```bash
argocd app rollback <app>
```

Without an ID this reverts to the most recent successful sync before the current one.

### Roll back to a specific history entry

```bash
argocd app rollback <app> <id>
```

The application's target revision is set to the revision recorded in that sync, and a sync is started automatically.

### Roll back by pinning an older Git revision

```bash
argocd app set <app> --revision <ref> && argocd app sync <app> --wait
```

Use this when you know the exact commit or tag to return to; the command updates the target and applies it in one step.

## Health and diffs

### Show the diff between live state and Git

```bash
argocd app diff <app>
```

Exit code 1 means differences exist, which makes this usable in scripts and CI checks. Add `--refresh` to compare against freshly fetched Git state.

### Wait for an application to become healthy and synced

```bash
argocd app wait <app> --health --sync
```

Exits non-zero on timeout or failure; useful as a gate in deployment pipelines. Combine with `--timeout <seconds>` to control how long to wait.

Commands adapted from the [Argo CD user guide](https://argo-cd.readthedocs.io/) by Argoproj contributors, used under its Apache 2.0 license terms.