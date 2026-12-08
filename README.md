# shared-rust-workflows

Reusable GitHub Actions workflows for my Rust projects: the CI of every
push and the releases that the apps update themselves from.

Used by diskmap, bar, launcher, notifications and stickynotes, and for CI
only by the libraries they share, egui-wayland and egui-theme.

## rust-build.yml: CI

Clippy (warnings are errors), tests and a release build, with `--locked`,
on Linux and optionally Windows. With `binaries`, the programs are
uploaded as `<binary>-x86_64-linux` and `<binary>-x86_64-windows.exe`.

`.github/workflows/build.yml` in an app:

```yaml
name: Build

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    uses: ThEeLxD192/shared-rust-workflows/.github/workflows/rust-build.yml@v1
    with:
      binaries: notifctl
      siblings: egui-theme egui-wayland
```

## rust-release.yml: releases

Started by hand: Actions → Publish Release → Run workflow, choosing patch
(0.1.0 → 0.1.1), minor (→ 0.2.0) or major (→ 1.0.0). It raises the version
in Cargo.toml and Cargo.lock, builds and tests with it, and only then
pushes the `chore(release): vX.Y.Z` commit and its tag to the default
branch and publishes the release with the binaries and `SHA256SUMS`. The
release notes name the sibling commits it was built with.

`.github/workflows/release.yml` in an app:

```yaml
name: Publish Release

on:
  workflow_dispatch:
    inputs:
      release_type:
        description: "Release version type (SemVer)"
        required: true
        default: patch
        type: choice
        options: [patch, minor, major]

permissions:
  contents: read

jobs:
  release:
    uses: ThEeLxD192/shared-rust-workflows/.github/workflows/rust-release.yml@v1
    with:
      release_type: ${{ inputs.release_type }}
      binaries: notifctl
      siblings: egui-theme egui-wayland
    permissions:
      contents: write
```

## Inputs

| Input | Workflows | Default | |
|---|---|---|---|
| `binaries` | both | `""` (build) | Space-separated binaries to publish; empty for a library |
| `windows` | both | `false` | Build on Windows too |
| `siblings` | both | `""` | Repositories of the same owner cloned beside the package, for path dependencies such as `../egui-wayland` |
| `apt_packages` | both | `libwayland-dev libxkbcommon-dev pkg-config` | Ubuntu packages to install first |
| `release_type` | release | | `patch`, `minor` or `major` |

The package must be a single crate (no workspace) with one three-part
SemVer version in `[package]`.

## Versions

Apps call `@v1`. A change that keeps the inputs working moves the `v1`
tag; one that breaks them is `v2`.
