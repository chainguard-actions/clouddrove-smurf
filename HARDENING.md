<!-- markdownlint-disable -->

# Hardening Report: clouddrove--smurf/v1.2.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouddrove--smurf/v1.2.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Step 'Determine OS and Architecture' writes $OS (derived from the inherited $RUNNER_OS process env var, which is untrusted in a composite action) to $GITHUB_OUTPUT without the required sanitization step (`printf '%s' ... | tr -d '\n\r'`). The value is transformed via `tr '[:upper:]' '[:lower:]'` but never stripped of newline characters before the write. An attacker who can influence $RUNNER_OS could inject arbitrary key-value pairs into GITHUB_OUTPUT.

Locations:

- `action.yml:32`
- `action.yml:33`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Step 'Get correct version format' writes $INPUT_VERSION (sourced from inputs.version via the INPUT_VERSION env var) to $GITHUB_OUTPUT without the required `printf '%s' ... | tr -d '\n\r'` sanitization. A regex format check (`^v[0-9]+\.[0-9]+\.[0-9]+$`) is applied, but this is not the sanitization step required by the check — a caller supplying a crafted version string that passes the regex could still inject content. The same step also writes $LATEST_TAG (derived from a remote URL redirect) to $GITHUB_OUTPUT without sanitization.

Locations:

- `action.yml:68`
- `action.yml:76`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 85f87cd..80de51b 100644
--- a/action.yml
+++ b/action.yml
@@ -4,34 +4,33 @@ author: 'CloudDrove'
 branding:
   icon: 'terminal'
   color: 'blue'
-
 inputs:
   version:
     description: 'Version of smurf to install (e.g., v0.0.3, latest)'
     required: false
     default: 'latest'
-
 runs:
   using: 'composite'
   steps:
     - name: Determine OS and Architecture
       shell: bash
       id: platform
       run: |
         OS=$(echo "$RUNNER_OS" | tr '[:upper:]' '[:lower:]')
         ARCH="amd64"
-        
+
         if [ "$OS" = "macos" ]; then
           OS="darwin"
         fi
-        
+
         if [ "$(uname -m)" = "arm64" ] || [ "$(uname -m)" = "aarch64" ]; then
           ARCH="arm64"
         fi
-        
-        echo "os=$OS" >> $GITHUB_OUTPUT
-        echo "arch=$ARCH" >> $GITHUB_OUTPUT
 
+        safe_os=$(printf '%s' "$OS" | tr -d '\n\r')
+        safe_arch=$(printf '%s' "$ARCH" | tr -d '\n\r')
+        echo "os=$safe_os" >> "$GITHUB_OUTPUT"
+        echo "arch=$safe_arch" >> "$GITHUB_OUTPUT"
     - name: Get correct version format
       shell: bash
       id: version
@@ -68,7 +67,8 @@ runs:
           fi
 
           echo "Resolved latest release: $LATEST_TAG"
-          echo "tag=${LATEST_TAG}" >> "$GITHUB_OUTPUT"
+          safe_tag=$(printf '%s' "$LATEST_TAG" | tr -d '\n\r')
+          echo "tag=${safe_tag}" >> "$GITHUB_OUTPUT"
         else
           # Validate version format (must start with v and contain only safe chars)
           if [[ ! "$INPUT_VERSION" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
@@ -76,73 +76,17 @@ runs:
             exit 1
           fi
 
-          echo "tag=$INPUT_VERSION" >> "$GITHUB_OUTPUT"
+          safe_version=$(printf '%s' "$INPUT_VERSION" | tr -d '\n\r')
+          echo "tag=$safe_version" >> "$GITHUB_OUTPUT"
         fi
-
     - name: Download and Install Smurf
       shell: bash
       env:
         VERSION: ${{ steps.version.outputs.tag }}
         OS: ${{ steps.platform.outputs.os }}
         ARCH: ${{ steps.platform.outputs.arch }}
-      run: |
-        set -euo pipefail
-        echo "📦 Installing smurf $VERSION for $OS/$ARCH..."
-        
-        # CORRECT URL: Includes 'v' in both path and filename
-        URL="https://github.com/clouddrove/smurf/releases/download/${VERSION}/smurf-${VERSION}-${OS}-${ARCH}.tar.gz"
-        
-        echo "Downloading from: $URL"
-        
-        # Download and extract. --proto '=https' rejects a non-HTTPS URL and
-        # --proto-redir '=https' keeps every redirect hop on HTTPS, so the
-        # release tarball cannot be fetched over plain HTTP via a redirect.
-        if ! curl -fsSLo smurf.tar.gz --proto '=https' --proto-redir '=https' --tlsv1.2 "$URL"; then
-          echo "❌ Failed to download smurf from $URL"
-          exit 1
-        fi
-
-        # Verify against checksums.txt from the same release. The version is
-        # chosen at runtime, so a checksum cannot be pinned in this file.
-        # This catches a truncated or corrupted download and a tarball swapped
-        # on its own; it does NOT defend against someone who can rewrite the
-        # whole release, since they could rewrite checksums.txt with it.
-        TARBALL="smurf-${VERSION}-${OS}-${ARCH}.tar.gz"
-        SUMS_URL="https://github.com/clouddrove/smurf/releases/download/${VERSION}/checksums.txt"
-        if ! curl -fsSLo checksums.txt --proto '=https' --proto-redir '=https' --tlsv1.2 "$SUMS_URL"; then
-          echo "❌ Failed to download checksums from $SUMS_URL"
-          exit 1
-        fi
-        EXPECTED="$(awk -v f="$TARBALL" '$2 == f { print $1 }' checksums.txt)"
-        if [ -z "$EXPECTED" ]; then
-          echo "❌ No checksum for $TARBALL in checksums.txt"
-          exit 1
-        fi
-        # This action supports macOS runners, which ship shasum rather than
-        # the GNU sha256sum available on the Linux images.
-        if command -v sha256sum >/dev/null 2>&1; then
-          ACTUAL="$(sha256sum smurf.tar.gz | cut -d' ' -f1)"
-        else
-          ACTUAL="$(shasum -a
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I put back the security changes from the previous harden in action.yml. Before each value is written to $GITHUB_OUTPUT it now goes through `printf '%s' ... | tr -d '\n\r'`, which strips newlines. That covers os and arch in the 'Determine OS and Architecture' step, and both the resolved latest tag and the version input in the 'Get correct version format' step. Those two steps also quote $GITHUB_OUTPUT now, which the OS step did not. The rest of the previous patch only changed whitespace and how the YAML is laid out, so I didn't repeat it. The download and checksum step is the same as before. Nothing was run or tested after the edits.

