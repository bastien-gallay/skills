# Releasing feature-torture

Maintainer-facing notes on how a release is cut. Not linked from the public README — internal reference.

## What a release actually ships

There is no build step in the repo itself. A release is:

1. A bumped `version` in `.claude-plugin/plugin.json`, the only place the version lives (`just check-versions` checks the root marketplace carries none).
2. A commit on `main` with that change, merged through a pull request.
3. A signed git tag `feature-torture/vX.Y.Z` on the merge commit.
4. A `CHANGELOG.md` entry describing what changed.
5. A `feature-torture-vX.Y.Z.skill` bundle attached to the GitHub Release — a zip archive with the `.skill` extension. Built by `just package` (locally or in CI when the tag is pushed).

Users pick up the release via:

- **Claude Code plugin channel** — `/plugin marketplace update skills` reads the new `plugin.json` version and refreshes its cache. Skipping the version bump is a silent freeze: users stay on the cached old code forever. **This is the single most important invariant the release process protects.**
- **vercel-labs/skills channel** — `npx skills update` re-clones the repo. No version field drives it; it always pulls latest `main`.
- **Claude Desktop / claude.ai channel** — users download `feature-torture-vX.Y.Z.skill` from the GitHub Release page. Updates are manual (re-download + re-install).

## Current process (manual)

`main` takes changes through pull requests only, so the release is cut
on a branch and tagged after the merge.

### Prerequisites

- `just`, `jq` and `gh` on `PATH`.
- A branch off an up-to-date `main`, working tree clean.
- The CHANGELOG.md "Unreleased" section is renamed to `## vX.Y.Z` for
  the version you're cutting.

### Steps

```sh
# 1. On the release branch: bump plugin.json and commit
#    (just release also creates a tag; delete it, the tag goes on the merge commit)
just release X.Y.Z
git tag -d feature-torture/vX.Y.Z

# 2. Push the branch, open the PR, merge it once CI is green
git push -u origin <branch>
gh pr create --fill

# 3. After the merge: tag the merge commit and push the tag
git switch main && git pull
git tag -s feature-torture/vX.Y.Z -m "Release feature-torture vX.Y.Z"
git push origin feature-torture/vX.Y.Z

# 4. Build the .skill artefact and create the GitHub Release
just package
gh release create feature-torture/vX.Y.Z dist/feature-torture-vX.Y.Z.skill \
  --title "feature-torture/vX.Y.Z" \
  --notes-file <changelog section>

# 5. Hub: a separate PR bumps the entry in the root registry.json
#    (version, updated) and rebuilds the page with `node docs/build.mjs`
```

Then reinstall locally with `claude plugin install feature-torture@skills`
(`/reload-plugins` in open sessions).

### Failure modes the process protects against

- **Forgot to bump `plugin.json`.** `just release` is the only way to bump versions; it edits `plugin.json`, the only file that carries the version. If you ever bump by hand, run `just check-versions` to confirm the root marketplace still carries none.
- **CHANGELOG drift.** `just release X.Y.Z` refuses to run unless `## vX.Y.Z` is present in `CHANGELOG.md`. No more "released v0.2.0 with v0.1.0 in the changelog."
- **Dirty working tree.** `just release` aborts if the tree is dirty.
- **Tag re-use.** Aborts if the tag already exists.

## Future automation

When the monorepo gains a `.github/workflows/feature-torture-release.yml`
(modelled on `bfw-release.yml`), the workflow will:

1. Trigger on `push` of a `feature-torture/v*` tag.
2. Run `just package`.
3. Create the GitHub Release with the `.skill` artefact attached.
4. Run `just check-versions` as a sanity gate.

Until that workflow exists, the manual `gh release create` step above is required.
