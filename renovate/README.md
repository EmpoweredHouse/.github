# Renovate preset

`default.json5` holds the Renovate rules that every EmpoweredHouse repository running Renovate
shares. A repository extends it by the commit of a release of the preset, and names the release's
tag in a comment:

```json5
// renovate-v1.0.0
extends: ["github>EmpoweredHouse/.github//renovate/default.json5#<commit>"],
```

A commit cannot change. A tag can move, and a branch can take a tag's name, so a repository does
not extend the preset by a tag.

The preset sets these rules:

- Renovate's recommended configuration, with the Dependency Dashboard.
- Actions pinned by commit.
- Renovate proposes another publisher's release 3 days after it was published.
- Renovate proposes a security fix 3 days after it was published too, whoever published it.
- Renovate proposes at once a release that has no date, such as an image on ghcr.io, and logs a
  warning. The delay does not guard such a release: the person who merges the pull request checks
  it.
- Renovate proposes at once what EmpoweredHouse publishes.
- The label `dependencies`.

Each repository adds its own managers, paths and pull request text.

## Change the preset

1. Open a pull request here. A change reaches each repository that moves to its commit.
2. After the merge, tag the merge commit on `main` as `renovate-vX.Y.Z`. Tag only a merge commit
   of a reviewed pull request. A ruleset keeps each `renovate-v*` tag on its commit, and only an
   administrator can make one.
3. In each repository, move `extends` to the full 40-character SHA of the tag's commit, with the
   new tag in its comment. Check that the SHA is the tag's before you merge:
   `gh api repos/EmpoweredHouse/.github/commits/renovate-vX.Y.Z --jq .sha`. GitHub serves a file at
   any commit it can find, an unmerged branch's included.

The preset extends only Renovate's own presets. A preset that it extended by a branch or a tag
could change what a commit of this file means.
