<!-- markdownlint-disable -->

# Hardening Report: clouddrove--smurf/v1.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouddrove--smurf/v1.3.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Determine OS and Architecture' step builds OS from the inherited process env var $RUNNER_OS with `OS=$(echo "$RUNNER_OS" | tr '[:upper:]' '[:lower:]')`. It then runs `echo "os=$OS" >> $GITHUB_OUTPUT` without stripping newlines first. This is a composite action, so the calling workflow controls the environment it inherits. A value containing a newline could add extra output keys. The case conversion does not remove CR or LF. Fix: set `safe=$(printf '%s' "$OS" | tr -d '\n\r')` and write `echo "os=$safe" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:32`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the 'Determine OS and Architecture' step now strips CR and LF from OS with printf | tr -d '\n\r' before writing os= to GITHUB_OUTPUT. Quoted "$GITHUB_OUTPUT" in both write lines.

