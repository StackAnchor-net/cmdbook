# Releases

Create, inspect and manage GitHub releases with the GitHub CLI (`gh`). A release bundles a Git tag with release notes and optional binary assets. Add `-R <owner>/<repo>` to any command to target a repository other than the one in the current directory.

## Creating releases

### Create a release from an existing tag

```bash
gh release create <tag> --title "<title>" --notes "<notes>"
```

The tag must exist on the remote; `gh` pushes it for you if it is only local and points at a commit in the repository. Add `--target <branch>` when creating the tag from a branch other than the default.

### Create a draft release without publishing it

```bash
gh release create <tag> --draft
```

Drafts are invisible to most API consumers until published. Promote one with `gh release edit <tag> --draft=false`.

### Create a release with uploaded assets

```bash
gh release create <tag> <file> --notes-file <changelog.md>
```

List every file to attach after the tag; `--notes-file` reads the release notes from a file instead of the command line. Add `--latest` to mark it as the newest release, and `--generate-notes` to let GitHub draft the notes from merged pull requests.

## Listing and viewing

### List releases in the repository

```bash
gh release list
```

Add `--limit <count>` to cap the output, or `-R <owner>/<repo>` for another repository.

### Show the details of a release

```bash
gh release view <tag>
```

Includes the tag, title, notes and the assets attached so far. Add `--web` to open it in a browser.

### Download the assets of a release

```bash
gh release download <tag>
```

Without flags, every asset is downloaded into the current directory. Use `--pattern "<glob>"` to pick files (for example `'*.tar.gz'`) and `-D <dir>` to choose the destination.

## Editing and deleting

### Edit the title or notes of a release

```bash
gh release edit <tag> --notes "<notes>"
```

`--title`, `--latest` and `--draft=false` work the same way; the command updates the release in place without touching the tag.

### Upload an additional asset to a release

```bash
gh release upload <tag> <file>
```

Add `--clobber` to replace an asset with the same name instead of failing.

### ⚠ Delete a release

```bash
gh release delete <tag> --yes
```

!!! warning
    The release, its notes and every attached asset are permanently removed. By default the Git tag itself is kept; add `--delete-branch` only when the tag names a branch you also want gone, because that branch's commits become unreachable from the repository view.

Commands adapted from the [GitHub CLI manual](https://cli.github.com/manual/) by GitHub contributors, used under its MIT license terms.