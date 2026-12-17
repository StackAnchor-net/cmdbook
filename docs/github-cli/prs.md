# Pull requests

Create, review and merge pull requests with the GitHub CLI (`gh`). Authenticate once with `gh auth login`; commands below run inside a Git clone of the target repository unless noted. Add `-R <owner>/<repo>` to any command to act on a repository other than the one in the current directory.

## Creating pull requests

### Create a pull request from the current branch

```bash
gh pr create --title "<title>" --body "<body>"
```

Add `--base <branch>` to target a branch other than the default, and `--draft` to open it as a draft. With no flags, `gh` opens an editor to compose the title and body.

### Create a pull request and review it immediately

```bash
gh pr create --fill --web
```

`--fill` uses the commit messages as title and body; `--web` opens the new pull request in a browser after creating it.

## Listing and viewing

### List open pull requests in the repository

```bash
gh pr list
```

Add `--author <user>` to filter by author, `--label <label>` by label, or `--state merged` for closed ones.

### Show the details of a pull request

```bash
gh pr view <number>
```

Add `--comments` to include the conversation, or `-w` to open it in the browser.

### Show the diff of a pull request

```bash
gh pr diff <number>
```

Pipe into `less -R` for a paginated, colorized view.

### Check out a pull request locally

```bash
gh pr checkout <number>
```

This creates a local branch tracking the pull request's head, so you can run and test the changes.

## Reviewing

### Approve a pull request

```bash
gh pr review <number> --approve
```

Use `--request-changes` with a `--body "<comment>"` to request changes, or `--comment` for a plain review comment.

### Merge a pull request with a merge commit

```bash
gh pr merge <number> --merge
```

`--squash` combines all commits into one; `--rebase` replays them onto the base branch. Add `--delete-branch` to remove the head branch after merging.

!!! warning
    Merging is irreversible on the remote branch: the pull request is closed and its commits land on the base branch. A squash or rebase merge also rewrites the commit history that collaborators may still have locally.

### Mark a pull request as ready for review

```bash
gh pr ready <number>
```

Fails if the pull request has merge conflicts or required checks are missing; resolve those first.

## Status and checks

### Show the CI status of a pull request

```bash
gh pr checks <number>
```

Lists every check with its state; exits non-zero while any check is pending or failing, which makes it usable as a gate in scripts. Add `--watch` to block until all checks finish.

Commands adapted from the [GitHub CLI manual](https://cli.github.com/manual/) by GitHub contributors, used under its MIT license terms.