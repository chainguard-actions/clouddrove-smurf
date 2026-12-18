<!-- markdownlint-disable -->

# Hardening Report: clouddrove--smurf/v1.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouddrove--smurf/v1.2.0** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 85f87cd..a2c57a1 100644
--- a/action.yml
+++ b/action.yml
@@ -4,34 +4,31 @@ author: 'CloudDrove'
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
+
         echo "os=$OS" >> $GITHUB_OUTPUT
         echo "arch=$ARCH" >> $GITHUB_OUTPUT
-
     - name: Get correct version format
       shell: bash
       id: version
@@ -76,73 +73,17 @@ runs:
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
-          ACTUAL="$(shasum -a 256 smurf.tar.gz | cut -d' ' -f1)"
-        fi
-        if [ "$EXPECTED" != "$ACTUAL" ]; then
-          echo "❌ Checksum mismatch for $TARBALL"
-          echo "   expected: $EXPECTED"
-          echo "   actual:   $ACTUAL"
-          exit 1
-        fi
-        echo "✅ Checksum verified for $TARBALL"
-        rm -f checksums.txt
-
-        tar -xzf smurf.tar.gz
-        chmod +x smurf
-        sudo mv smurf /usr/local/bin/
-        rm smurf.tar.gz
-        
-        echo "✅ smurf installed successfully!"
-
+      run: "set -euo pipefail\necho \"\U0001F4E6 Installing smurf $VERSION for $OS/$ARCH...\"\n\n# CORRECT URL: Includes 'v' in 
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** prior-fix

**Notes:**

I re-applied the one security change from the previous harden to action.yml. When the user gives an explicit version, its value now has newlines and carriage returns stripped (printf | tr -d '\n\r') before it goes to $GITHUB_OUTPUT. The vX.Y.Z format check should already reject such a value, so this is extra protection. I also quoted $GITHUB_OUTPUT in the platform step. Everything else in the previous patch was whitespace and YAML formatting, because the download step was re-serialized as one quoted string. The download step in the current file already has those protections: HTTPS-only curl, checksum verification and the version format check. I left it as it is. Nothing was run to test this.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the 'Determine OS and Architecture' step of action.yml, OS is now passed through printf '%s' "$OS" | tr -d '\n\r' before it is written to $GITHUB_OUTPUT. For real runners nothing else changes, because RUNNER_OS never contains a newline. No other files were changed, and I didn't run the action to test it.

