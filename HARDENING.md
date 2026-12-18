<!-- markdownlint-disable -->

# Hardening Report: clouddrove--smurf/v1.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouddrove--smurf/v1.3.0** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The 'Determine OS and Architecture' step builds OS from the inherited process env var $RUNNER_OS with `OS=$(echo "$RUNNER_OS" | tr '[:upper:]' '[:lower:]')`. It then runs `echo "os=$OS" >> $GITHUB_OUTPUT` without stripping newlines first. This is a composite action, so the calling workflow controls the environment it inherits. A value containing a newline could add extra output keys. The case conversion does not remove CR or LF. Fix: set `safe=$(printf '%s' "$OS" | tr -d '\n\r')` and write `echo "os=$safe" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:32`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 85f87cd..0256aba 100644
--- a/action.yml
+++ b/action.yml
@@ -29,8 +29,9 @@ runs:
           ARCH="arm64"
         fi
         
-        echo "os=$OS" >> $GITHUB_OUTPUT
-        echo "arch=$ARCH" >> $GITHUB_OUTPUT
+        safe=$(printf '%s' "$OS" | tr -d '\n\r')
+        echo "os=$safe" >> "$GITHUB_OUTPUT"
+        echo "arch=$ARCH" >> "$GITHUB_OUTPUT"
 
     - name: Get correct version format
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

Put the previous fix back in the 'Determine OS and Architecture' step of action.yml. OS now has CR and LF removed (printf '%s' "$OS" | tr -d '\n\r') before it is written to GITHUB_OUTPUT, and the $GITHUB_OUTPUT redirects are now quoted. This matches the earlier patch exactly. Nothing was run or tested in this pass.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the 'Get correct version format' step now strips newlines from both LATEST_TAG and INPUT_VERSION right before writing them to $GITHUB_OUTPUT: each is passed through printf '%s' | tr -d '\n\r' into safe_tag or safe_version. The existing regex checks are unchanged, so behavior stays the same. Nothing was run to test this.

