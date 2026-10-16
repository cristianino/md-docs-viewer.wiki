# Desarrollo

## Estructura

```
cmd/mdocs/          CLI (Cobra): un archivo por grupo de comandos
assets/             embebidos: mermaid.min.js, logo.svg, AGENTS.md
templates/          plantillas embebidas
internal/brand/     brand.config.json y extracción de colores del SVG
internal/docs/      docs.config.json; Markdown → HTML (goldmark) con anclas,
                    reescritura de enlaces entre .md, modos web/print
internal/project/   check y context
internal/pdfnav/    lector de outline y escritura incremental (portada,
                    etiquetas de página, modo de visor), sin dependencias
internal/server/    HTTP, generación de PDF (chromedp) y draw.io
```

## Pruebas

```bash
gofmt -l . && go vet ./... && go test ./... && go run . check --strict
```

`internal/docs` prueba enlaces, anclas, modos, `[TOC]` y la lógica del índice. `internal/pdfnav` prueba la codificación de strings PDF. `internal/server` prueba que el XML de draw.io sea válido y los modos de exportación.

## CI (`.github/workflows/ci.yml`)

Corre en cada PR y en cada push a `master`. Los nombres de los jobs son los que aparecen como *checks* del PR:

| Check | Qué valida |
|---|---|
| `formato, vet y go.mod` | `gofmt -l .` vacío, `go vet ./...`, `go mod tidy` sin cambios |
| `test (ubuntu-latest)`, `test (windows-latest)`, `test (macos-latest)` | `go build ./...` y `go test ./...` (con `-race` en Linux) |
| `prueba de punta a punta` | `check --strict` del repo; `init`, `new`, `index`, `delete`, `export`; `build all` con Chrome (PDF válido y al menos un diagrama nativo); `serve --base-path /docs --exports static`; `healthcheck`; el paquete de release no contiene `.go` |
| `imágenes Docker` | build de `--target full` y `--target slim`; la imagen completa arranca, responde `/healthz` y genera un PDF dentro del contenedor |

Para que sean obligatorios: *Settings → Branches → Add branch ruleset* (o *Branch protection rule*) para `master` → *Require status checks to pass* → agregar los seis checks.

## Releases (`.github/workflows/release.yml`)

```bash
git tag v1.0.0 && git push origin v1.0.0       # v1.0.0-rc1 → pre-release
```

1. Vuelve a correr todo el CI.
2. `scripts/package.sh` arma un paquete por plataforma: linux, darwin y windows, cada uno en amd64 y arm64.
3. Crea el GitHub Release con notas automáticas, los paquetes y `checksums.txt` (SHA-256).
4. Publica las imágenes multi-arquitectura `ghcr.io/cristianino/mdocs:<versión>` / `:latest` (con Chromium) y `:<versión>-slim` / `:slim`.

Contenido de cada paquete (`mdocs_<versión>_<os>_<arch>.tar.gz`, o `.zip` en Windows): binario `mdocs`/`mdocs.exe` con la versión fijada, `brand.config.json`, `docs.config.json`, `docs/`, `logo.svg`, `AGENTS.md`, `README.md`, `LICENSE`, `deploy/` e `INICIO.md`. **No incluye código fuente.** Las plantillas y Mermaid van dentro del binario, así que alcanza con descomprimir y correr `./mdocs serve`.

Para generar un paquete en local: `scripts/package.sh v1.0.0 windows amd64` (deja el `.zip` en `release/`).

## Dependencias

Dependabot abre PRs una vez al mes, para los módulos Go y para las GitHub Actions. Esos PRs pasan por el mismo CI y se mergean solo si quedan en verde.
- `github.com/chromedp/*` llega en **un solo PR**: actualizar chromedp sin cdproto, o al revés, rompe la compilación.
- Las actions también llegan agrupadas en un PR.
- Si una dependencia exige una versión más nueva de Go, Dependabot la sube en `go.mod`. El CI y el `Dockerfile` (`GOTOOLCHAIN=auto`) siguen esa versión.

## Ramas y commits

Desarrollo basado en tronco (trunk-based) sobre `master`, sin gitflow:
- Ramas cortas desde `master` (`feat/...`, `fix/...`, `docs/...`) que se integran pronto.
- Commits cortos en inglés, en formato convencional (`feat:`, `fix:`, `docs:`, `chore:`).
- Sin trailers de co-autor.

## Actualizar Mermaid

```bash
npm pack mermaid@<versión> && tar xzf mermaid-*.tgz package/dist/mermaid.min.js
cp package/dist/mermaid.min.js assets/mermaid.min.js
```

Después de actualizar, revisa la exportación a draw.io. Depende de las clases del SVG (`g.node`, `g.edgePaths`, `LS-*`/`LE-*`, `messageLine0/1`, `actor`, `note`).
