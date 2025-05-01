[The `delivery` GitHub Actions workflow](https://github.com/victor-gp/lucario-vscode-theme/actions) does most of the heavy lifting but there are some things that should be handled before & after so everything goes as planned. This document covers those.

## Pre

### Clear the room

- [ ] Make sure you're on the `main` branch.
- [ ] Merge whatever needs merging.
- [ ] Stash anything not in a commit.
- [ ] Changelog: Validate that all changes are recorded, especially user-facing ones.
  - Edit them in if they don't, and commit this change separately.

### Make the version commit

- [ ] Changelog: Update the "Unreleased" heading with the version number and the date.
  - Follow the format: `v{VERSION_NUMBER} - {YYYY-mm-dd}`.
- [ ] Changelog: Drop empty subsections (e.g., Workbench) from the current version's changelog.
- [ ] `git add CHANGELOG.md`
- [ ] Bump the project's version with `npm`:

    ```sh
    npm version "X.Y.Z" --force --message "🚩 %s"
    ```

  - Follow [the below guidelines](#annex-1-criteria-for-bumping-versions) to decide which version number you must bump.
  - The `--force` option is so that the command doesn't fail because of the Changelog changes in staging.

- [ ] Validate the result of `npm version`, expectations:
  - the command exited ok and made a commit, with the following changes...
  - the version was bumped in `package.json` and `package-lock.json`,
  - the Changelog's heading change is included,
  - a Git tag `vX.Y.Z` was added pointing to the commit.
  - **If it didn't work:** reset to the previous commit and try again, from the beginning.

### Trigger the GHA workflow

- [ ] Push the tag, by name better than with a blanket `push --tags`:

    ```sh
    git push
    git push tag vX.Y.Z
    ```

## GitHub Actions workflow

[The workflow](https://github.com/victor-gp/lucario-vscode-theme/actions) performs the following actions:

- Publishes the extension [on the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=victor-gp.lucario-theme).
- Creates a draft release [on GitHub](https://github.com/victor-gp/lucario-vscode-theme/releases) with the required assets.

## Post

### Finalize the release

- [ ] Check that [the workflow](https://github.com/victor-gp/lucario-vscode-theme/actions) worked correctly.
  - Ensure that the 'Publish to Visual Studio Marketplace' step finished correctly. Look at the `vsce` command output in the logs.
  - On [the VS Marketplace](https://marketplace.visualstudio.com/items?itemName=victor-gp.lucario-theme), the 'Version' field remains stale for a while but the 'Last updated' timestamp is reflected immediately.
- [ ] Review [the GitHub draft release](https://github.com/victor-gp/lucario-vscode-theme/releases), go on its Edit page and hit publish.

### Test the new version

- [ ] Wait until the update shows up on [the VS Marketplace extension page](https://marketplace.visualstudio.com/items?itemName=victor-gp.lucario-theme).
- [ ] Update `Lucario Theme` on VS Code and validate that the changes are all included.

### Restore project state

- [ ] Add [an Unreleased section](#annex-2-unreleased-section-template) at the top of the Changelog.
- [ ] Pop any stash you created in the Pre steps.

## Annexes

### Annex 1: Criteria for bumping versions

[The project's criteria for bumping versions](#todo) are not really SemVer.

### Annex 2: Unreleased section template

```md
## Unreleased

### Syntax

### Workbench

### Other changes

```
