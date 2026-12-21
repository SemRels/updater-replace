# updater-replace

[![Latest Release](https://img.shields.io/github/v/release/SemRels/updater-replace?label=version&color=blue)](https://github.com/SemRels/updater-replace/releases/latest)
[![CI](https://github.com/SemRels/updater-replace/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/updater-replace/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/updater-replace)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/updater-replace/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/updater-replace)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/updater-replace)](https://api.reuse.software/info/github.com/SemRels/updater-replace)

Generic pre-tag updater for semrel. It replaces regular expressions or literal
text in arbitrary project files, validates expected match counts before writing,
and preserves file modes and existing CRLF line endings.

This plugin is distributed as the standalone Go binary
`semrel-plugin-updater-replace`. Semrel executes the binary as a subprocess,
provides plugin configuration through `SEMREL_PLUGIN_*` environment variables,
provides release context through `SEMREL_*` environment variables, reads
standard output, and treats exit code `0` as success and any non-zero exit code
as failure. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/updater-replace
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/updater-replace/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/updater-replace:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/updater-replace:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/updater-replace/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

Use the plugin during `pre-tag` so the changed files are available to the
release commit:

```yaml
plugins:
  - uses: "@semrel/updater-replace"
    phase: pre-tag
    args:
      files: README.md,docs/**/*.md
      ignore: docs/archive/**
      from: 'version-\d+\.\d+\.\d+'
      to: 'version-${nextRelease.version}'
      countMatches: "true"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `files` | `SEMREL_PLUGIN_FILES` | Required | File patterns, including recursive `**` globs. Comma, semicolon, or newline-separated. | None |
| `ignore` | `SEMREL_PLUGIN_IGNORE` | Optional | Exclusion patterns, same separators as `files`. | None |
| `from` | `SEMREL_PLUGIN_FROM` | Required | Go regular expression to match. | None |
| `to` | `SEMREL_PLUGIN_TO` | Optional | Replacement string and template. | Empty string |
| `literal` | `SEMREL_PLUGIN_LITERAL` | Optional | Treat `from` as literal text. | false |
| `flags` | `SEMREL_PLUGIN_FLAGS` | Optional | Go regexp flags: `i`, `m`, `s`, and `U`. | None |
| `countMatches` | `SEMREL_PLUGIN_COUNT_MATCHES` | Optional | Include match counts in the per-file summary. | false |
| `replacements` | `SEMREL_PLUGIN_REPLACEMENTS` | Optional | YAML or JSON array for multiple rules. When set, it replaces the flat options. | None |

The flat form configures one rule. Because semrel passes each `args` value
through one environment variable, use a YAML block scalar for structured rules:

```yaml
plugins:
  - uses: "@semrel/updater-replace"
    phase: pre-tag
    args:
      replacements: |
        - files: ["README.md", "docs/**/*.md"]
          ignore: ["docs/archive/**"]
          from: 'version-\d+\.\d+\.\d+'
          to: 'version-${nextRelease.version}'
          countMatches: true
          results:
            - file: README.md
              hasChanged: true
              numMatches: 1
              numReplacements: 1
        - files: Dockerfile
          from: '^ARG VERSION=.*$'
          flags: m
          to: 'ARG VERSION=${nextRelease.version}'
```

`files`, `ignore`, and `from` accept either a string or a list. Multiple `from`
patterns run in order. Replacement strings use Go regexp expansion, so `$1` and
`${name}` capture references are supported.

## Templates

The `to` value supports:

| Template | Source |
|---|---|
| `${nextRelease.version}` | `SEMREL_VERSION` / `SEMREL_NEXT_VERSION` |
| `${lastRelease.version}` | `SEMREL_CURRENT_VERSION` |
| `${gitTag}` / `${tag}` | `SEMREL_TAG_NAME` |
| `${channel}` / `${branch}` | `SEMREL_BRANCH` |
| `${date}` | Current UTC date (`YYYY-MM-DD`) |
| `${SEMREL_VERSION}` and other listed `SEMREL_*` names | Corresponding release environment variable |

## Examples

README badge:

```yaml
from: 'version-\d+\.\d+\.\d+'
to: 'version-${nextRelease.version}'
```

Dockerfile:

```yaml
from: '^ARG VERSION=.*$'
flags: m
to: 'ARG VERSION=${nextRelease.version}'
```

Source constant:

```yaml
from: 'const Version = "[^"]+"'
to: 'const Version = "${nextRelease.version}"'
```

## Assertions and atomic writes

Every rule is evaluated in memory first. All `results` assertions must pass
before any file is written, preventing partial updates when a regular expression
drifts. Writes use a temporary file in the target directory followed by an
atomic rename and retain the original permission bits.

In a semrel dry run, the plugin performs matching, templating, and assertion
validation, reports files it would update, and writes nothing.

The plugin prints modified paths to stdout, one per line, and diagnostics to
stderr. A missing file match, invalid pattern, failed assertion, or write error
exits non-zero.

## Local development

```bash
task test
task build
```

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/updaters/updater-replace/
