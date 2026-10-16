# Plantillas

Las plantillas van embebidas en el binario. Para personalizar una, copia la original del repositorio (`templates/`) a la carpeta `templates/` de tu proyecto con el mismo nombre. mdocs usa la del proyecto si existe y la relee en cada request.

| Archivo | Se usa en | Datos disponibles |
|---|---|---|
| `page.gohtml` | `/doc/{id}` | `.Brand`, `.Docs`, `.ActiveID`, `.ActiveDoc`, `.Content`, `.Headings` (`Level`, `Text`, `ID`), `.AccentFaint` |
| `print.gohtml` | `/print` (PDF) | `.Brand`, `.Sections` (`Doc`, `Anchor`, `Content`, `TOC` con `Level`, `Text`, `Anchor`), `.Date`, `.ShowCover`, `.ShowBody`, `.AccentFaint` |
| `mermaid-export.gohtml` | `/mermaid-export` (draw.io) | `.Blocks` (`Index`, `Code`) |

Contratos que debe respetar `print.gohtml` para que el PDF siga funcionando:
- Fijar `window.__mermaidDone = true` cuando termine de renderizar.
- Cada número de página del índice va en un elemento con `data-page-of="{ancla}"`.
- Las cabeceras de sección son `<h1 id="{{.Anchor}}">` y no debe haber otros `h1` en el cuerpo, salvo el del índice.
- Separar portada (`.ShowCover`) y cuerpo (`.ShowBody`).

`mermaid-export.gohtml` debe llenar `window.__exports` y fijar `window.__diagramsDone = true` (ver [[Exportar draw.io]]).

Funciones extra de plantilla: `add`. Métodos de `.Brand`: `PoweredByLabel`, `PoweredByLink`.
