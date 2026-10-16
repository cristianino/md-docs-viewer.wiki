# Templates

The templates are embedded in the binary. To customize one, copy the original from the repository's `templates/` folder into your project's `templates/` folder with the same name. mdocs uses the project's copy when it exists and re-reads it on every request.

| File | Used by | Data available |
|---|---|---|
| `page.gohtml` | `/doc/{id}` and `/indice` | `.Brand`, `.Docs`, `.PageTitle`, `.ActiveID`, `.ActiveDoc`, `.Content`, `.Headings` and `.OnPage` (`Level`, `Text`, `ID`), `.IsIndex`, `.Index` (`Doc`, `Headings`), `.Base`, `.Slash`, `.PDFURL`, `.DrawioURL`, `.AccentFaint` |
| `print.gohtml` | `/print` (PDF) | `.Base`, `.Brand`, `.Sections` (`Doc`, `Anchor`, `Content`, `TOC` with `Level`, `Text`, `Anchor`), `.Date`, `.ShowCover`, `.ShowBody`, `.AccentFaint` |
| `mermaid-export.gohtml` | `/mermaid-export` (draw.io) | `.Base`, `.Blocks` (`Index`, `Code`) |

Prefix every absolute URL with `{{.Base}}` so `--base-path` and static exports keep working. Page links use `{{.Base}}/doc/{id}{{.Slash}}`: `.Slash` is `/` in static exports and empty on the server. A download button should only be rendered when `.PDFURL` / `.DrawioURL` is not empty.

`print.gohtml` must keep these contracts for the PDF to work:
- set `window.__mermaidDone = true` once rendering is done;
- put each table-of-contents page number in an element with `data-page-of="{anchor}"`;
- use `<h1 id="{{.Anchor}}">` for section headers, with no other `h1` in the body except the table of contents heading;
- keep the cover (`.ShowCover`) and the body (`.ShowBody`) separate.

`mermaid-export.gohtml` must fill `window.__exports` and set `window.__diagramsDone = true` (see [[draw.io Export]]).

Extra template function: `add`. `.Brand` methods: `PoweredByLabel`, `PoweredByLink`.
