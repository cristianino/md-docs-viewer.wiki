# Installation

## From a release (no Go needed)

Download the package for your platform from [Releases](https://github.com/cristianino/md-docs-viewer/releases):

| File | Contents |
|---|---|
| `mdocs_<version>_<os>_<arch>.tar.gz` (`.zip` on Windows) | Binary, `brand.config.json`, `docs.config.json`, sample `docs/`, `logo.svg`, `AGENTS.md`, `skill/`, `deploy/`, `QUICKSTART.md`. **No source code.** Platforms: linux, darwin and windows, each in amd64 and arm64 |
| `mdocs-skill_<version>.zip` | The skill for claude.ai (see [[AI Agents]]) |
| `checksums.txt` | SHA-256 of every file |

```bash
tar xzf mdocs_1.0.0_linux_amd64.tar.gz && cd mdocs_1.0.0_linux_amd64
./mdocs serve                  # http://localhost:3000
```

Release files are built once, when the release is published, by GitHub Actions from the tagged commit, and stored as fixed assets. Nothing is compiled when you download them, and `checksums.txt` lets you verify them.

## Docker

```bash
docker run -p 8080:8080 -v "$PWD:/work:ro" ghcr.io/cristianino/mdocs          # with Chromium
docker run -p 8080:8080 -v "$PWD:/work:ro" ghcr.io/cristianino/mdocs:slim     # without Chrome
```

See [[Deployment]].

## From source

Requires Go 1.26 or newer. With an older Go, the default `GOTOOLCHAIN=auto` downloads the required version on the first build.

```bash
git clone https://github.com/cristianino/md-docs-viewer.git
cd md-docs-viewer
go build -o mdocs .          # Linux / macOS
go build -o mdocs.exe .      # Windows
```

To set the version shown by `mdocs --version`:

```bash
go build -ldflags "-X github.com/cristianino/mdocs/cmd/mdocs.Version=1.0.0" -o mdocs .
```

Binaries are not committed (`/mdocs` and `/mdocs.exe` are in `.gitignore`).

These are embedded in the binary and need no extra files:
- `mermaid.min.js` (10.9.3): the viewer and the PDF work without internet access;
- the `page.gohtml`, `print.gohtml` and `mermaid-export.gohtml` templates;
- the default logo, `AGENTS.md` and the skill.

## Chrome / Chromium

Chrome is only used by `mdocs build`, `mdocs export` (unless `--no-pdf --no-drawio`) and the **Download PDF** / **Download .drawio** buttons. The viewer (`mdocs serve`) does not need it.

Lookup order:
1. global flag `--chrome <path>`;
2. environment variable `MDOCS_CHROME`;
3. chromedp's auto-detection: `google-chrome`, `chromium`, `chrome` on the `PATH`, plus the standard Windows and macOS install paths.

```bash
# Windows (Git Bash)
export MDOCS_CHROME="/c/Program Files/Google/Chrome/Application/chrome.exe"
# Linux
mdocs build --chrome /usr/bin/chromium
```

When running as root or in a container without user namespaces, Chrome needs `--no-sandbox`. mdocs adds it automatically for root on Linux, or when `MDOCS_NO_SANDBOX=1` is set.

PDF bookmarks need a recent Chrome (2024 or newer) with `generateDocumentOutline` support. With an older one the PDF is still produced, but without bookmarks or page numbers in the table of contents.
