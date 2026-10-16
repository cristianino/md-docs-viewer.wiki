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
go vet ./...
go test ./...
```

`internal/docs` prueba enlaces, anclas y modos. `internal/pdfnav` prueba la codificación de strings PDF. `internal/server` prueba que el XML de draw.io sea válido y los modos de exportación.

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
