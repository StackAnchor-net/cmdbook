# GitHub Actions

Run, watch and debug workflow runs with the GitHub CLI (`gh`). Add `-R <owner>/<repo>` to any command to target a repository other than the one in the current directory. Authenticate first with `gh auth login`.

## Workflow runs

### List recent workflow runs

```bash
gh run list
```

Add `--workflow <name>` to filter by workflow file, `--branch <branch>` by branch, or `--status failure` for failed runs only.

### Watch a run until it finishes

```bash
gh run watch
```

Without an ID this watches the most recent run of the current branch. The command streams job progress and exits with the run's conclusion, so it works as a CI gate in scripts.

### Show the logs of a run

```bash
gh run view <run-id> --log
```

Add `--log-failed` to show only the steps that failed, which is usually what you want after a red X.

### Re-run a failed workflow

```bash
gh run rerun <run-id> --failed
```

`--failed` re-runs only the failed jobs; drop it to re-run everything. Only completed runs can be re-run.

### Cancel a running workflow

```bash
gh run cancel <run-id>
```

The run stops at its next checkpoint; jobs already finished keep their results.

## Workflow files

### List the workflows defined in the repository

```bash
gh workflow list
```

Shows each workflow's name, file path and enabled state.

### Enable or disable a workflow

```bash
gh workflow enable <name-or-id>
```

Use `gh workflow disable <name-or-id>` to stop a workflow from running on its triggers. Disabled workflows keep their history.

### Trigger a workflow manually

```bash
gh workflow run <name-or-file> --ref <branch>
```

Only works for workflows with a `workflow_dispatch` trigger. Add `-f <key>=<value>` for each input the workflow declares; repeat the flag for multiple inputs.

## Run details and artifacts

### Show which jobs ran in a workflow run

```bash
gh run view <run-id> --jobs
```

Lists every job with its conclusion and the steps it executed.

### Download the artifacts produced by a run

```bash
gh run download <run-id>
```

Without `--name`, all artifacts of the run are downloaded into the current directory. Use `--name <artifact>` for one, or `-D <dir>` to choose the destination.

### Delete an artifact from a run

```bash
gh api -X DELETE repos/<owner>/<repo>/actions/artifacts/<artifact-id>
```

!!! warning
    The artifact and its files are permanently removed and cannot be recovered through the API. Run-level retention policies will expire artifacts eventually anyway, but delete only what you no longer need.

Commands adapted from the [GitHub CLI manual](https://cli.github.com/manual/) by GitHub contributors, used under its MIT license terms.