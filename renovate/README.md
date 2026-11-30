# Renovate preset

`default.json5` holds the Renovate rules that every EmpoweredHouse repository running Renovate
shares. A repository extends it by a tag:

```json5
extends: ["github>EmpoweredHouse/.github//renovate/default.json5#renovate-v1.0.0"]
```

The preset sets these rules:

- Renovate's recommended configuration, with the Dependency Dashboard.
- Actions pinned by commit.
- Another publisher's release is proposed 3 days after it was published. A release with no date,
  such as an image on ghcr.io, is proposed at once, with a warning on the Dependency Dashboard.
- What EmpoweredHouse publishes is proposed at once.
- The label `dependencies`.

Each repository adds its own managers, paths and pull request text.

## Change the preset

1. Open a pull request here. A change reaches every repository that moves to the new tag.
2. After the merge, tag the merge commit `renovate-vX.Y.Z`. A ruleset keeps these tags from moving
   or being deleted.
3. In each repository, move the tag in its `renovate.json5`.
