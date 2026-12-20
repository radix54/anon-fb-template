[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE.md)

# repo-template

GitHub template for every anon-fb repository.

## Use

1. On GitHub, mark this repository as a template (Settings > Template repository).
2. Create each anon-fb repository with **Use this template**.
3. Replace this README, then set the module path:
   `go mod init github.com/radix54/<repo>`

## What it gives every repository

| File | Purpose |
| --- | --- |
| `.github/workflows/ci.yml` | Vet, race tests, golangci-lint, govulncheck; WebAssembly build, ShellCheck and Docker build when those files exist |
| `.github/pull_request_template.md` | Crypto review checklist |
| `.github/dependabot.yml` | Weekly updates for Go modules, actions and base images |
| `.golangci.yml` | Linters, gosec included |
| `Makefile` | `init` (Go tools, hooks), `test`, `vet`, `lint`, `vuln`, `shellcheck` (native or Docker), `fuzz`, `tidy` |
| `SECURITY.md` | Private vulnerability reporting |
| `.editorconfig`, `.gitignore` | Shared conventions; secrets and `go.work` are never committed |
| `.githooks/commit-msg` | Checks `<type>: <description>` subjects; POSIX sh, so it runs on Linux, macOS and Git for Windows |
| `.gitattributes` | Keeps LF line endings for hooks and scripts on Windows checkouts |

## Commit messages

Run `make init` once after cloning: it installs golangci-lint and govulncheck and
enables the hook (`git config core.hooksPath .githooks`, also in submodules).
Subjects must read `<type>: <description>`, with `<type>` one of feat, fix, docs,
style, refactor, perf, test, chore and a description of at most 50 characters.
Merge, revert, `fixup!`, `squash!` and `amend!` subjects that Git writes are accepted.
On Windows, if the hook loses its executable bit, run
`git update-index --chmod=+x .githooks/commit-msg`.

## Private modules

The library repositories are private, so Go fetches `github.com/radix54/*` with
git instead of the public proxy and checksum database (`GOPRIVATE`).

- **CI**: the `go` job sets `GOPRIVATE` and, before `go` runs, rewrites
  `https://github.com/radix54/` to an HTTPS URL that carries the repository
  secret `GO_MODULES_TOKEN`. The `docker` job passes the same secret to
  `docker build` as the BuildKit secret `go_modules_token`.
- **Dockerfile**: mount the secret for the `go mod download` step only, so the
  token never reaches a layer:

  ```dockerfile
  ENV GOPRIVATE=github.com/radix54/*
  COPY go.mod go.sum* ./
  RUN --mount=type=secret,id=go_modules_token,env=GO_MODULES_TOKEN \
      GIT_CONFIG_COUNT=1 \
      GIT_CONFIG_KEY_0="url.https://x-access-token:${GO_MODULES_TOKEN}@github.com/radix54/.insteadOf" \
      GIT_CONFIG_VALUE_0="https://github.com/radix54/" \
      go mod download
  ```

- **Locally**: run once `go env -w GOPRIVATE='github.com/radix54/*'` and
  `git config --global url."git@github.com:radix54/".insteadOf "https://github.com/radix54/"`,
  so that git uses your SSH key.

The token is a fine-grained personal access token owned by radix54, with
read-only access to the contents of the library repositories. Add it as an
Actions secret and as a Dependabot secret, both named `GO_MODULES_TOKEN`, in
every repository that imports them.

## Authors
### Group: Deep Thought
- 267234 Marco Egidio Pusceddu (@MARCO5P)
- 267646 Lorenzo Radice (@ozneroL541)

## License
Copyright (C) 2026 Marco Egidio Pusceddu, Lorenzo Radice

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see http://www.gnu.org/licenses/.
