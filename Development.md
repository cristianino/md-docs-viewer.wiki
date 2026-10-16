# Development

## Code layout

```
cmd/mdocs/          CLI (Cobra), one file per group of commands
assets/             embedded files: mermaid.min.js, logo.svg, AGENTS.md
skills/mdocs/       the agent skill (SKILL.md), embedded for "mdocs skill"
templates/          embedded HTML templates
internal/brand/     brand.config.json and SVG color extraction
internal/docs/      docs.config.json; Markdown → HTML (goldmark) with anchors,
                    links between .md files, web/print modes, page registry
internal/project/   check and context
internal/pdfnav/    PDF outline reader and incremental writer (cover, page
                    labels, viewer mode), no dependencies
internal/server/    HTTP server, PDF (chromedp), draw.io, static export
scripts/package.sh  release packaging
```

## Tests

```bash
gofmt -l . && go vet ./... && go test ./... && go run . check --strict
```

What each package's tests cover:
- `internal/docs`: links, anchors, modes, `[TOC]` and the page registry;
- `internal/pdfnav`: PDF string encoding;
- `internal/server`: that the draw.io XML is valid, and the export modes.

## CI (`.github/workflows/ci.yml`)

Runs on every PR and every push to `master`. The job names are the PR *checks*:

| Check | What it validates |
|---|---|
| `lint (gofmt, vet, go.mod)` | `gofmt -l .` is empty, `go vet ./...` passes, `go mod tidy` changes nothing |
| `test (ubuntu-latest)`, `test (windows-latest)`, `test (macos-latest)` | `go build ./...` and `go test ./...`, with `-race` on Linux |
| `e2e` | See the list below |
| `docker images` | Builds `--target full` and `--target slim`; the full image starts, answers `/healthz` and generates a PDF inside the container |

The `e2e` check covers:
- the repository passes `check --strict`;
- `init`, `new`, `index`, `delete`, `export`, `skill install` and `skill zip`;
- `build all` with Chrome produces a valid PDF and at least one native diagram;
- `serve --base-path /docs --exports static` and `healthcheck`;
- the release package contains no `.go` files.

To make the checks required: *Settings → Branches → Add branch ruleset* (or *Branch protection rule*) for `master` → *Require status checks to pass* → add the six checks.

## Releases (`.github/workflows/release.yml`)

Start a release in either of two ways:

```bash
git tag v1.0.0 && git push origin v1.0.0       # v1.0.0-rc1 → pre-release
```

or open *Actions → release → Run workflow*, type the version, and the workflow creates the tag on the selected commit.

1. The full CI runs again.
2. `scripts/package.sh` builds one package per platform (linux, darwin and windows, each in amd64 and arm64), plus `mdocs-skill_<version>.zip` with `SKILL.md` and the linux/amd64 binary.
3. The GitHub Release is created with generated notes, the packages and `checksums.txt` (SHA-256).
4. The multi-arch images are pushed: `ghcr.io/cristianino/mdocs:<version>` and `:latest` with Chromium, `:<version>-slim` and `:slim` without Chrome.

Each package (`mdocs_<version>_<os>_<arch>.tar.gz`, or `.zip` on Windows) contains:
- the `mdocs` / `mdocs.exe` binary, with its version set;
- `brand.config.json`, `docs.config.json`, `docs/` and `logo.svg`;
- `AGENTS.md`, `skill/`, `README.md`, `LICENSE`, `deploy/` and `QUICKSTART.md`.

It **contains no source code**. Templates and Mermaid live inside the binary, so unpacking and running `./mdocs serve` is enough.

Artifacts are compiled once, when the release runs, from the exact commit of the tag, and stored as fixed release assets; downloading never triggers a build.

To build a package locally: `scripts/package.sh v1.0.0 windows amd64` writes the `.zip` to `release/`.

## Dependencies

Dependabot opens PRs once a month for Go modules and GitHub Actions. They go through the same CI and are only merged when green.
- **chromedp:** `github.com/chromedp/*` arrives as **a single PR**, because updating chromedp without cdproto, or the other way round, breaks the build.
- **Actions:** updates are grouped into one PR as well.
- **Go version:** when a dependency needs a newer Go, Dependabot raises it in `go.mod`. CI and the `Dockerfile` (`GOTOOLCHAIN=auto`) follow that version.

## Branches and commits

Trunk-based development on `master`, no gitflow:
- **Branches** are short-lived, cut from `master` (`feat/...`, `fix/...`, `docs/...`, `ci/...`) and merged soon.
- **Commits** are short, in English, using conventional prefixes (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`).
- **No co-author trailers.**

## Updating Mermaid

```bash
npm pack mermaid@<version> && tar xzf mermaid-*.tgz package/dist/mermaid.min.js
cp package/dist/mermaid.min.js assets/mermaid.min.js
```

After updating, check the draw.io export. It depends on SVG classes such as `g.node`, `g.edgePaths`, `LS-*`/`LE-*`, `messageLine0/1`, `actor` and `note`.
