# ci

The strict golangci-lint configuration and the [Task](https://taskfile.dev) tasks that every fndtn Go project shares, so all of them lint at the same level.

- `base.yml` enables every golangci-lint linter except the deprecated ones and `exhaustruct_v5`, and tightens their settings. It holds nothing specific to one project.
- `go.yml` provides the tasks `lint-config`, `fmt`, `lint`, `test` and `ready`.

A project includes `go.yml` from a release and keeps its own settings in `.golangci.local.yml`, at least the modules depguard allows. `task lint-config` downloads the `base.yml` of the same release and merges the local file over it into `.golangci.yml`, appending lists and replacing other values. It runs again only when `.golangci.local.yml` or the release changes, and `fmt` and `lint` run it first.

## Requirements

- [Task](https://taskfile.dev) 3.51.1 or later
- [yq](https://github.com/mikefarah/yq) v4
- [golangci-lint](https://golangci-lint.run) v2.15.0 or later
- curl

## Use it in a project

Include a release in the project's `Taskfile.yml`, pinned by the SHA-256 of its `go.yml`, and define `build`, which `ready` runs after `lint` and `test`:

```yaml
version: '3'

includes:
  go:
    taskfile: https://raw.githubusercontent.com/fndtn-sh/ci/v1.0.0/go.yml
    checksum: <sha256 of go.yml>
    flatten: true

tasks:
  build:
    cmds:
      - go build ./...
```

`curl -fsSL https://raw.githubusercontent.com/fndtn-sh/ci/v1.0.0/go.yml | shasum -a 256` prints the checksum. With it pinned, Task runs the include without asking to trust it, in CI too, and fails if the file changes.

Task downloads `go.yml` on every run; offline, run it with `--offline` to use the cached copy.

Write `.golangci.local.yml` with the project's own settings:

```yaml
linters:
  settings:
    depguard:
      rules:
        modules:
          allow:
            - github.com/fndtn-sh/example
```

Add `/.task/` to `.gitignore`, and mark the generated configuration in `.gitattributes`, so GitHub folds it in pull requests:

```gitattributes
.golangci.yml linguist-generated=true
```

Run `task ready`, then commit `Taskfile.yml`, `.golangci.local.yml` and the generated `.golangci.yml`. golangci-lint-action reads `.golangci.yml` as usual, so CI's lint job needs neither Task nor this repository.

## Update a project

Change the release in the include's URL and run `task ready`. Task rejects the old checksum and prints the new one: review the release, put the new checksum in the include, run `task ready` again and commit.

## Release

Change `base.yml` or `go.yml`, run `task ready` here to verify the configuration, try the change in a project by pointing its include at the branch and running `task --force lint-config`, then tag the commit with the next `vX.Y.Z` and push the tag.
