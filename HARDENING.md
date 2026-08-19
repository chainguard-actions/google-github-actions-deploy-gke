<!-- markdownlint-disable -->

# Hardening Report: google-github-actions--deploy-gke/v0.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **google-github-actions--deploy-gke/v0.0.4** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Multiple workflow files contain `uses:` references pinned to mutable tags rather than full 40-character commit SHAs, making them vulnerable to supply-chain attacks if the tag is moved.

- `.github/workflows/draft-release.yml` line 17: `uses: 'google-github-actions/.github/.github/workflows/draft-release.yml@v3'`
- `.github/workflows/integration.yml` line 43: `uses: 'google-github-actions/auth@v2'`
- `.github/workflows/integration.yml` line 57: `uses: 'google-github-actions/get-gke-credentials@v2'`
- `.github/workflows/release.yml` line 8: `uses: 'google-github-actions/.github/.github/workflows/release.yml@v3'`

Locations:

- `.github/workflows/draft-release.yml:17`
- `.github/workflows/integration.yml:43`
- `.github/workflows/integration.yml:57`
- `.github/workflows/release.yml:8`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned all four unpinned `uses:` references to full commit SHAs:
- `.github/workflows/draft-release.yml` line 17: `google-github-actions/.github/.github/workflows/draft-release.yml@v3` → `@29c6d38eeb974133b4b66401985f7c70cf4a6681 # v3`
- `.github/workflows/integration.yml` line 43: `google-github-actions/auth@v2` → `@c200f3691d83b41bf9bbd8638997a462592937ed # v2`
- `.github/workflows/integration.yml` line 57: `google-github-actions/get-gke-credentials@v2` → `@64bc7249bbcf78056bb92f14d3cedc2da193946c # v2`
- `.github/workflows/release.yml` line 8: `google-github-actions/.github/.github/workflows/release.yml@v3` → `@29c6d38eeb974133b4b66401985f7c70cf4a6681 # v3`

All SHAs were resolved using lookup_action_sha. Original tags preserved as inline comments.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

Fixed script injection in entrypoint.sh by: (1) switching shebang from #!/bin/sh to #!/bin/bash to enable array support; (2) replacing the string-based gke_deploy_command variable with a bash array where each flag and its value is a separate double-quoted element; (3) appending optional arguments (-n namespace, -x expose_port, -f k8s_manifests) as separate quoted array elements using +=(); (4) executing the command via "${gke_deploy_command[@]}" so each element is a separate, properly quoted word — eliminating word-splitting and shell metacharacter injection for all user-supplied inputs.

