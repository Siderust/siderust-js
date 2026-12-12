# Contributing

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) in English, with optional scopes and breaking-change markers. Preserve the PR title and meaningful body when squash merging.

Install `uv tool install commitizen==4.20.1` and use `cz commit` locally. CI validates PR titles.

Commitizen is the sole supported public JavaScript release-version and changelog generator. Do not edit release version fields or generated changelog sections manually. From a clean release branch with all tags:

```sh
cz bump --yes --dry-run --check-consistency
cz bump --yes --check-consistency
```

The hook synchronizes the public Node and Web package.json versions and tracked npm lockfile metadata. Internal Rust transport crates retain their own implementation versions; vendored backends, dependencies and generated WASM package metadata are not public npm release authorities.

Review the generated commit and tag. Run existing Node/Web builds and tests and verify the npm registry versions before publishing either package. Publish from the validated release commit on main. If squash merging, recreate the tag on the validated merged commit using `cz version --project --tag`. No separate manual version/changelog procedure is supported.

Migration baseline: both public npm manifests declare 1.0.0. The untagged historical 0.1.0 notes are preserved verbatim in `CHANGELOG.history.md`, linked from `CHANGELOG.md`, because Commitizen requires a corresponding tag for an existing versioned changelog heading. No Git release tags exist. The first Commitizen release uses the current npm manifest version, preserves the historical notes, and creates the first real release tag; do not fabricate retroactive tags. Confirm published npm versions before the first release. The internal Rust transport versions remain independent.

Initialize the shared DevOps tooling with `git submodule update --init --recursive` before using Commitizen. Preserve the Conventional Commit PR title as the merge commit subject.
