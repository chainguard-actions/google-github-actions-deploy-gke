<!-- markdownlint-disable -->

# Hardening Report: google-github-actions--deploy-gke/v0.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `1`

Action **google-github-actions--deploy-gke/v0.0.4** was hardened automatically. 0 finding(s) were identified and resolved across 1 iteration(s).

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Fixed entrypoint.sh by replacing the unsafe command-string-building pattern with POSIX sh's `set --` mechanism. Instead of building `gke_deploy_command` as a string with unquoted variable interpolations and executing it via `${gke_deploy_command}`, the script now uses `set -- gke-deploy run -i "${image}" ...` to accumulate each argument as a properly double-quoted discrete word. Optional arguments (namespace, expose_port, k8s_manifests) are appended via `set -- "$@" -flag "${var}"`. The final command is executed with `exec "$@"`, which prevents word-splitting and shell metacharacter interpretation entirely.

