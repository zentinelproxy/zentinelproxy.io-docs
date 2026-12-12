+++
title = "Release Process"
weight = 10
updated = 2026-12-12
+++

How a Zentinel release is made: the release PR, the tag, what the release
workflow does, the version bump that follows, and the documentation, agent and
bundle steps around it.

## Versions

A release has two versions (see [Versioning](/appendix/versioning/)):

- **CalVer release** (`YY.MM_N`, e.g. `26.12_16`): the tag, the GitHub release,
  the archives and the container image. The first release of a month starts a
  new series at `_1`; every later release that month increments `N`.
- **Crate version** (SemVer, `0.6.x`): the version of `zentinel-common`,
  `zentinel-config`, `zentinel-agent-protocol` and `zentinel-proxy` on
  crates.io.

The release workflow publishes the crates at **the version in `Cargo.toml` plus
one patch**, then bumps `main` to that version. So at the moment of tagging,
`Cargo.toml` names the *previous* release's crate version, and the release's own
crate version is one higher. The changelog records the published one.

## Release steps

### 1. Release PR

On a branch from `main`, edit `CHANGELOG.md` only:

- Move the entries under `## [Unreleased]` into a new section
  `## [YY.MM_N] - YYYY-MM-DD`, followed by `**Crate version:** <Cargo.toml + 1>`
  and a short summary paragraph. Leave `## [Unreleased]` empty above it.
- Add a row to the **Release Overview** table, above the previous release:

  ```
  | [26.12_16](#261216---2026-12-11) | 0.6.83 | 2026-12-11 | Highlights |
  ```

Do not change `Cargo.toml`; the workflow does that. Open the PR as
`chore: prepare release YY.MM_N`, let CI pass and squash-merge it.

### 2. Tag

Tag the merge commit with an annotated tag. The message names the version in
`Cargo.toml` at that commit:

```bash
git fetch origin
git tag -a 26.12_16 -m "Release 26.12_16 (semver 0.6.82)" <merge-commit>
git push origin 26.12_16
```

Pushing a tag that matches `YY.MM_N` starts `.github/workflows/release.yml`.

### 3. Release workflow

| Job | What it does |
|-----|--------------|
| Validate Version | Checks the tag format and computes the crate version (`Cargo.toml` + 1) |
| Build | Builds `linux-amd64`, `linux-arm64`, `darwin-amd64` and `darwin-arm64`, and the CycloneDX and SPDX SBOMs |
| Docker Build | Builds the container image from the Linux binaries without pushing it |
| Sign Binaries | Packs each platform into `zentinel-<release>-<platform>.tar.gz` and signs it with cosign (keyless, GitHub OIDC) |
| Publish to crates.io | Runs after every build has succeeded. Bumps the versions, commits the bump, then publishes `zentinel-common`, `zentinel-config`, `zentinel-agent-protocol` and `zentinel-proxy` in that order, skipping a crate already published at that version |
| Docker Push | Pushes `ghcr.io/zentinelproxy/zentinel:<release>` and `:latest` (amd64 and arm64), signs the image and attests its SBOM |
| Create Release | Creates the GitHub release with the archives, their `.bundle` signatures and `.sha256` files, `checksums.txt` and the SBOMs. The notes are the release's changelog section |
| SLSA Provenance | Attaches SLSA v1.0 provenance for the archives |

Nothing is published until all four builds succeed. If a build fails or is
cancelled for reasons outside the code (a runner or a download), re-run the
failed jobs:

```bash
gh run rerun <run-id> --failed
```

Publishing skips crates that are already on crates.io, so re-running after a
partial publish is safe.

To check that a tag would build without publishing anything, run the workflow
by hand (`workflow_dispatch`) with the release version and `dry-run` left on.

### 4. Version bump

After publishing, the workflow commits
`chore: bump version to <crate version> for release <release>`. Branch protection
blocks the direct push to `main`, so the workflow opens the bump as a PR from
`chore/bump-<crate version>` instead.

**Merge the bump PR before the next release.** Until it is merged, `main`
still names the old crate version, and the next release would try to publish
a version that already exists.

### 5. Documentation

In [zentinelproxy.io-docs](https://github.com/zentinelproxy/zentinelproxy.io-docs):

- `.github/workflows/build.yml`: set `ZENTINEL_RELEASE` to the release and
  `ZENTINEL_SHA256` to the SHA-256 of its `linux-amd64` archive. Change both
  together. Take the hash from the release's `.sha256` file and check that it
  matches `checksums.txt`. CI validates every KDL example against this binary.
- `config.toml`: set `software_version` (shown in the footer).
- `content/appendix/changelog.md` and `content/appendix/versioning.md`: add the
  release.
- `content/operations/upgrade-guide.md`: add a row when the release changes
  behaviour or configuration.

The first release of a month also moves the version picker to the new series:

1. Refresh `content/v/<previous series>/` to the docs as they stood at the end
   of that month.
2. Copy the top-level docs into `content/v/<new series>/`.
3. Add `in_search_index = false` to every `_index.md` in both snapshots. The
   setting is per section, not inherited. Without it the search index outgrows
   Cloudflare Pages' 25 MiB file limit.
4. In `config.toml`, set `[extra.versions] current` to the new series, label it
   `latest` at `/`, and list the previous series at `/v/<series>/`.

## Agent releases and the bundle

Agents live in their own repositories (`zentinelproxy/zentinel-agent-<name>`)
and use SemVer. `zentinel bundle install` installs the agent versions pinned in
`bundle-versions.lock`.

### Release an agent

1. Open a PR that sets the version in `Cargo.toml` and the agent's own entry
   in `Cargo.lock` (and its changelog, if it keeps one). Merge it.
2. Tag the merge commit `vX.Y.Z` with the message `Release X.Y.Z` and push the
   tag.
3. The agent's release workflow checks that the tag matches `Cargo.toml`,
   builds every platform from the tag and uploads
   `zentinel-<name>-agent-X.Y.Z-<platform>.tar.gz` with its `.sha256`, for
   `linux-x86_64`, `linux-aarch64` and `darwin-aarch64` unless the lock's
   `[platforms]` lists others for that agent. A few agents ship a binary with
   another name (`[binary_names]` in the lock).

Agents depend on `zentinel-agent-protocol`, which is published with every
Zentinel release at the release's crate version. An agent picks up protocol
changes when it is rebuilt against the new crate.

### Pin it in the bundle

The lock file exists in four places, and all four must be identical:

| Copy | Used by | Check |
|------|---------|-------|
| `bundle-versions.lock` in zentinel | The binary embeds it; `zentinel bundle install` uses it | CI job **Bundle lock** |
| `crates/proxy/bundle-versions.lock` in zentinel | The crate on crates.io (`cargo publish` only packages files inside the crate) | CI job **Bundle lock** |
| `data/bundle-versions.lock` in api.zentinelproxy.io | `/v1/bundle/` and the agent API, which `zentinel bundle update` reads | **Bundle drift** |
| `data/bundle-versions.lock` in registry.zentinelproxy.io | The versions and "In the bundle" badges on the registry cards | **Bundle drift** |

1. Release the agent first. The **Bundle lock** job downloads every asset the
   lock points at and fails if one is missing.
2. In zentinel, change the version in both lock files and add an entry under
   `## [Unreleased]` → `### Changed` in `CHANGELOG.md`. Open the PR as
   `deps(bundle): pin <Agent> X.Y.Z`.
3. After it merges, copy zentinel's `bundle-versions.lock` unchanged to the
   API and registry repositories (`data/bundle-versions.lock`). Their
   **Bundle drift** checks fail when a copy differs from zentinel's `main`.
   Always change zentinel first; never edit a copy.

The API and registry serve the new versions as soon as they deploy.
`zentinel bundle install` installs them from the next Zentinel release, which
embeds the updated lock.

## Fixing a bad release

Releases are not withdrawn or re-tagged. Fix the problem on `main` and make a
new release. If a published crate is broken, yank it so new dependency
resolution skips it:

```bash
cargo yank --version 0.6.83 zentinel-proxy
```

Only the latest release receives fixes; there are no long-term-support
branches and no backports. See
[Versioning](/appendix/versioning/#community-support) and the project's
[security policy](https://github.com/zentinelproxy/zentinel/blob/main/SECURITY.md).

## Checklist

- [ ] `## [Unreleased]` has every user-facing change since the last release
- [ ] Release PR: changelog section with `**Crate version:**` (`Cargo.toml` + 1) and overview row; CI green; merged
- [ ] Annotated tag `YY.MM_N` on the merge commit, message `Release YY.MM_N (semver <Cargo.toml>)`
- [ ] Release workflow green; four archives, signatures, checksums, SBOMs and provenance on the release
- [ ] Four crates at the new version on crates.io
- [ ] Bump PR `chore/bump-<version>` merged
- [ ] Docs: release pinned (`ZENTINEL_RELEASE`, `ZENTINEL_SHA256`, `software_version`), changelog, versioning, upgrade guide; version picker on the first release of a month

## Next Steps

- [Contributing](../contributing/) - How to contribute
- [PR Process](../pr-process/) - Submitting changes
- [Testing](../testing/) - Testing requirements
- [Supply Chain Security](/operations/supply-chain/) - Verifying signatures, SBOMs and provenance
