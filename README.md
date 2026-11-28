# Renovate Shared Config

Shareable Renovate presets for jacaudi repositories.

## Usage

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>jacaudi/renovate-config:base"]
}
```

## Presets

| Preset | Description |
|--------|-------------|
| `base` | Base config with common settings, the Renovate commit convention below, and GitHub Actions grouping |
| `go` | Go projects - runs `go mod tidy`, groups ginkgo/gomega and Go toolchain bumps, matches `go-version` inputs in reusable workflow calls |
| `python` | Python - pins to n-1 version |
| `kubernetes` | K8s operators - groups `k8s.io/*` and `sigs.k8s.io/controller-runtime` |
| `helm` | Helm charts - groups chart dependencies |
| `automerge` | Auto-merge patch updates after 3 days |
| `fork` | Enable processing on forked repos |

## Renovate commit convention

`base` gives every update the same branch, label and commit message:

| What | Value |
|------|-------|
| Branch | `renovate/<dependency>` |
| Label | `type/renovate` |
| Commit and PR title | `deps(renovate): upgrading <package> from <old_version> to <new_version>` |
| Grouped update | `deps(renovate): upgrading <group name>` (the PR body lists each package's versions) |

The commit type is `deps`. A repo released by release-please needs a visible
`{"type": "deps", "section": "Dependencies"}` entry in `changelog-sections`
(release-please's default sections leave `deps` out, so those commits are
dropped from the changelog and open no release), and a semantic-release repo
that should release on dependency updates needs a `{"type": "deps", "release":
"patch"}` release rule. A repo that sets
`commitMessagePrefix` or `labels` itself keeps its own value for those keys.

## Example

```json
{
  "extends": [
    "github>jacaudi/renovate-config:base",
    "github>jacaudi/renovate-config:go",
    "github>jacaudi/renovate-config:kubernetes"
  ]
}
```
