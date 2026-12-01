# Releases

Each versioned repository follows these rules. The Git and PR rules are in
[CONTRIBUTING.md](../CONTRIBUTING.md).

## What is versioned

`ck-os`, `ck-forge`, `ck-hub` and `ck-protocol`. `ck-infra` and `ck-website` are not versioned: they ship from `main`.

## Versions and tags

- [SemVer](https://semver.org), tag `vX.Y.Z`.
- Stay on `0.x` until the first stable contract. `1.0.0` comes only from a deliberate commit with a
  `Release-As: 1.0.0` footer.
- The type of each commit decides the next version (release-type `simple`, `bump-minor-pre-major`):

| Commit | Bump while `0.x` | Bump from `1.0` |
|---|---|---|
| `fix`, `perf` | patch | patch |
| `feat` | minor | minor |
| `feat!`, `fix!`, `BREAKING CHANGE` | minor | major |
| `docs`, `test`, `ci`, `chore`, `refactor`, `build` | no release | no release |

## Flow

1. Every push to `develop` runs the shared [release-please workflow](../.github/workflows/release-please.yml)
   with `target-branch: develop`. Releases are cut from `develop` so they never wait for a promotion to `main`
   (a `main` that is not promoted never releases), the release PR goes through the same flow as every other change,
   and every versioned repository works the same way.
2. It keeps one PR open on `develop`, titled `chore: release X.Y.Z`, with the changelog and `version.txt`.
3. Merging that PR tags `vX.Y.Z` on `develop` and creates the GitHub Release, marked Latest.
4. The repository's release jobs (they run only when `release_created` is `true`) build the files from the tag.
5. `main` is promoted from `develop` by a merge-commit PR when the public site or production should follow. A release does not wait for it.

## Release files

File names never change between releases, so `/releases/latest/download/<file>` links always give the newest one.
Every release has `SHA256SUMS.txt` and a signed build provenance attestation for each file
(`gh attestation verify <file> --repo contest-keeper/<repo>`).

| Repository | Files |
|---|---|
| `ck-forge` | `keeper-forge-setup-x64.exe`, `ck-forge-windows-x64.exe`, `keeper-forge-macos-universal.dmg` (only while the repository variable `CK_MACOS_CI` is `true`), `update.json`, `SHA256SUMS.txt` |
| `ck-os` | `ck-os-patch.tar.gz`, `ck-agent-linux-x64`, `SHA256SUMS.txt` |
| `ck-hub` | image `ghcr.io/contest-keeper/ck-hub:X.Y.Z` (and `:latest`) with an SBOM and provenance |
| `ck-protocol` | no files, the tag is the release |

## Pre-release channel

`ck-forge` publishes a rolling pre-release tagged `dev` from every push to `develop`. It is never marked Latest.

## New versioned repository

- `release-please-config.json`: `release-type` `simple`, `bump-minor-pre-major` `true`, `include-component-in-tag`
  `false`, `initial-version` `0.1.0`, all under `packages` for `"."`.
- `.release-please-manifest.json`: exactly `{}` for a repository that has never been released (release-please reads
  it, and it fails when the file is missing; a manifest with a version in it would count that version as released).
- `version.txt`.
- `.github/workflows/release.yml`: runs on push to `develop`, calls the shared `release-please.yml` with
  `target-branch: develop` and the secret `RELEASE_PLEASE_TOKEN`.
- Every release job has `if: needs.release-please.outputs.release_created == 'true'`.
