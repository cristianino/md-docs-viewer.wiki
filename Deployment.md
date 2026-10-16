# Deployment

There are two ways to publish documentation:

| | Static site (`mdocs export`) | Server (`mdocs serve`) |
|---|---|---|
| Where | S3 + CloudFront, GitHub Pages, Netlify, Cloudflare Pages, nginx | VPS, Docker, Kubernetes, AWS Lambda |
| Chrome on the server | No: only while exporting, on your machine or in CI | Only with `--exports live` |
| Changes to the `.md` files | Export again | Visible immediately (re-read on every request) |
| PDF and `.drawio` | Pre-built in `descargas/` | `live`: on request · `static`: from `dist/` · `off`: no buttons |

## Server options

Each option can be given as a flag or as an environment variable. When both are set, the flag wins.

| Flag | Variable | Default | Use |
|---|---|---|---|
| `--host` | `MDOCS_HOST` | `""` (all) | `127.0.0.1` behind a proxy; `0.0.0.0` in containers |
| `-p, --port` | `PORT` | `3000` | |
| `--base-path` | `MDOCS_BASE_PATH` | `""` | URL prefix such as `/docs`, normalized (`docs/` → `/docs`) |
| `--exports` | `MDOCS_EXPORTS` | `live` | `live`, `static` or `off` |
| `--dist` | `MDOCS_DIST` | `dist` | Folder where `static` looks for the newest `.pdf` and `.drawio` |
| `--chrome` (global) | `MDOCS_CHROME` | auto-detection | Chrome executable |
| | `MDOCS_NO_SANDBOX=1` | automatic when running as root | Run Chrome without its sandbox (containers without user namespaces) |

Behavior:
- **`/healthz`** answers `200 ok`, also outside `--base-path`. Use it for load balancers, Docker's `HEALTHCHECK` and Lambda Web Adapter readiness. `mdocs healthcheck` queries it and exits with 0 or 1.
- **`--base-path /docs`**: `/docs` redirects to `/docs/`, which redirects to the first document. Everything outside `/docs/` returns 404, except `/healthz`. Every URL in the HTML, the PDF and the draw.io export carries the prefix.
- **`--exports live`**: files are generated one at a time, so concurrent requests never start several Chromes. The result is cached in memory until a project file changes: configs, `.md`, `docs/`, `templates/` or `logo.svg`.
- **Startup on Linux** warns when Chrome is not found and `--exports` is `live`.
- **Headers** on every response: `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`.
- **`/files/`** only serves files inside the project, never `.json` or hidden files.
- **`SIGINT`/`SIGTERM`** stop the server gracefully, waiting up to 10 s for in-flight requests. Timeouts are 10 s to read headers and 120 s for idle connections.

## Static site: `mdocs export`

```bash
mdocs export -o site --base-path /docs      # Chrome only here
mdocs export --no-pdf --no-drawio           # no Chrome at all
```

| Flag | Default | |
|---|---|---|
| `-o, --out` | `site` | Output folder |
| `--base-path` | `MDOCS_BASE_PATH` or `""` | Path where the site will be published |
| `--no-pdf`, `--no-drawio` | `false` | Skip the downloads (and their buttons) |
| `--mode` | `auto` | draw.io export mode |
| `--json` | `false` | `{out, basePath, pages, files, pdf, drawio, diagrams, warnings}` |

Layout:
- `index.html`, which redirects to the first document;
- `doc/{id}/index.html` and `indice/index.html`;
- `descargas/`, with the PDF and the `.drawio`;
- `assets/mermaid.min.js` and `logo.svg`;
- `files/`, with only the images the documents use;
- `404.html`.

Links end in `/` (`/docs/doc/guia/`), so they work without extra rules on S3 website hosting, GitHub Pages, Netlify and nginx.

### GitHub Pages

Copy [`deploy/github-pages.yml`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/github-pages.yml) to `.github/workflows/docs.yml` in your documentation repository, and enable Pages with *Source: GitHub Actions*. The workflow builds mdocs, runs `mdocs check` and exports with `--base-path /<repo-name>`.

### S3 + CloudFront

```bash
mdocs export -o site
aws s3 sync site s3://my-bucket --delete
```
- With the S3 *website* endpoint, set `index.html` as the index document and `404.html` as the error document.
- With CloudFront in front of the REST endpoint (OAC), add a CloudFront Function that rewrites URIs ending in `/` to `.../index.html`.

### nginx

See option B in [`deploy/nginx.conf`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/nginx.conf).

## VPS without Docker

```bash
mdocs serve --host 127.0.0.1 --port 8080 --base-path /docs
```
- **Proxy:** option A in [`deploy/nginx.conf`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/nginx.conf). Keep `proxy_read_timeout 120s`, because the first PDF can take a while.
- **Service:** [`deploy/mdocs.service`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/mdocs.service), a hardened systemd unit with read-only access to the documentation.
- **PDF and draw.io:** install Chromium (`apt install chromium`) to generate them live. To keep Chrome off the server, run `mdocs build` before each deploy and use `--exports static`.

## Docker

Images are published with each release:

```bash
docker run -p 8080:8080 -v "$PWD:/work:ro" ghcr.io/cristianino/mdocs          # with Chromium
docker run -p 8080:8080 -v "$PWD:/work:ro" ghcr.io/cristianino/mdocs:slim     # distroless, no Chrome
```

Or build them from the repository:

```bash
docker build -t mdocs .                       # full, with Chromium
docker build -t mdocs:slim --target slim .    # distroless, no Chrome (~20 MB)
```

| Image | Base | User | Defaults |
|---|---|---|---|
| `mdocs` (`full`) | `debian:bookworm-slim` + `chromium` | `mdocs` (uid 10001) | `serve` on `0.0.0.0:8080`, `exports=live`, `MDOCS_NO_SANDBOX=1` |
| `mdocs:slim` | `distroless/static-debian12:nonroot` | `nonroot` | `serve` on `0.0.0.0:8080`, `exports=static` |

- **Health check:** both images include a `HEALTHCHECK` that runs `mdocs healthcheck`.
- **Build stage:** compiles the Go code for the target platform from the build machine's architecture, without emulation. It follows the Go version in `go.mod` (`GOTOOLCHAIN=auto`).
- **Compose:** [`deploy/docker-compose.yml`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/docker-compose.yml) binds the port to `127.0.0.1` for the proxy and sets `shm_size` for Chrome.
- **CI:** both images are built on every PR, and the CI checks that the full image starts and generates a PDF inside the container.

## AWS Lambda

Chrome inside Lambda is heavy and slow on cold starts, so the PDF and the `.drawio` are generated in CI and Lambda serves them in `static` mode:

```bash
docker build -t mdocs:slim --target slim /path/to/md-docs-viewer     # or use ghcr.io/cristianino/mdocs:slim
cd my-docs && mdocs build                                           # creates dist/
docker build -f deploy/lambda/Dockerfile -t my-docs-lambda .
# push to ECR and create the function from the image; expose it with a Function URL or API Gateway
```

[`deploy/lambda/Dockerfile`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/lambda/Dockerfile) adds [AWS Lambda Web Adapter](https://github.com/awslabs/aws-lambda-web-adapter) 0.9.1 to the `slim` image, with `PORT=8080` and readiness on `/healthz`. If the function is published under a prefix (a REST API Gateway stage or a domain mapping), set `MDOCS_BASE_PATH` to that prefix.

If you don't need a server, a static site on S3 + CloudFront is simpler and cheaper.

> The Lambda setup follows the official adapter documentation, but it has not been deployed to AWS. The `slim` image, `static` mode, `--base-path` and `/healthz` it relies on are tested in CI.
