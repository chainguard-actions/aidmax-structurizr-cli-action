<!-- markdownlint-disable -->

# Hardening Report: aidmax--structurizr-cli-action/v1.30.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **aidmax--structurizr-cli-action/v1.30.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action references a mutable image tag instead of a SHA digest. `image: 'docker://ghcr.io/aidmax/structurizr-cli-docker:latest'` uses the `:latest` tag, which can be silently replaced with a different (potentially malicious) image at any time. It must be pinned to a specific SHA digest, e.g. `image: 'docker://ghcr.io/aidmax/structurizr-cli-docker@sha256:<64-hex-char-digest>'`.

Locations:

- `action.yml:43`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned the Docker image reference in action.yml from `docker://ghcr.io/aidmax/structurizr-cli-docker:latest` to `docker://ghcr.io/aidmax/structurizr-cli-docker:latest@sha256:c1a49f39c69e646d8ad64f7b457f061aae93254bc30da9e4f8aeed3ab9d9b7b2`, preserving the `docker://` scheme and `:latest` tag while adding the immutable SHA digest.

