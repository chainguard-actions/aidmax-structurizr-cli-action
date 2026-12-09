<!-- markdownlint-disable -->

# Hardening Report: aidmax--structurizr-cli-action/v1.30.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **aidmax--structurizr-cli-action/v1.30.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://ghcr.io/aidmax/structurizr-cli-docker:latest'`. Anyone who can push to that tag can change the code that runs, so pin it as ghcr.io/aidmax/structurizr-cli-docker@sha256:<digest>.

Locations:

- `action.yml:42`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 23ebc0d..5b8f177 100644
--- a/action.yml
+++ b/action.yml
@@ -38,7 +38,7 @@ inputs:
     required: false
 runs:
   using: 'docker'
-  image: 'docker://ghcr.io/aidmax/structurizr-cli-docker:latest'
+  image: 'docker://ghcr.io/aidmax/structurizr-cli-docker:latest@sha256:c1a49f39c69e646d8ad64f7b457f061aae93254bc30da9e4f8aeed3ab9d9b7b2'
   args:
     - 'push'
     - '-id'

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://ghcr.io/aidmax/structurizr-cli-docker:latest@sha256:c1a49f39c69e646d8ad64f7b457f061aae93254bc30da9e4f8aeed3ab9d9b7b2 (digest resolved via registry), keeping the docker:// scheme and the tag inline. This matches the previous harden's patch. Docker args left unchanged (argv, not shell).

