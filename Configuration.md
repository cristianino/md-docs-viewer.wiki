# Configuration

All paths are relative to the project folder: the current one, or the one given with `-C <dir>`.

## brand.config.json

| Field | Type | Default | Used for |
|---|---|---|---|
| `primaryColor` | string | `#1a202c` | Sidebar, headers, headings |
| `accentColor` | string | `#3182ce` | Links, buttons, active borders |
| `companyName` | string | `Mi Empresa` | Cover, PDF footer, viewer footer |
| `docsTitle` | string | `Documentación` | Under the logo, cover, output file names |
| `description` | string | `""` | PDF cover and `<meta name="description">` |
| `docsYear` | string | current year | Viewer footer |
| `poweredBy` | bool | `false` | Shows "Powered by" in the viewer and on the cover |
| `poweredByText` | string | `mdocs` | Attribution text |
| `poweredByUrl` | string | the mdocs repository when there is no custom text; empty otherwise | Attribution link |

If the file is missing, the defaults are used. If the JSON is invalid, `serve` answers 500 and `check` reports an error.

`mdocs init` creates it by asking for company, title, description, year and "powered by" (**off** by default), and takes the colors from `logo.svg`.

## docs.config.json

An ordered list. Its order is the order in the sidebar, in the indexes and in the PDF.

```json
[
  { "id": "intro", "file": "docs/01-intro.md", "title": "Introduction", "subtitle": "Overview" }
]
```

| Field | Rule |
|---|---|
| `id` | Unique. It is the URL `/doc/{id}` and the PDF anchor `#doc-{id}`. Use lowercase and hyphens (`check` warns otherwise) |
| `file` | Path to the `.md`, relative to the project root |
| `title` | Sidebar, indexes and PDF section header |
| `subtitle` | Optional |

To avoid editing it by hand, use `mdocs new`, `delete`, `add`, `index`, `remove` and `list` (see [[Commands]]).

## Logo and colors

`logo.svg` is served at `/logo.svg`; if it is missing, the embedded logo is used. `mdocs generate-styles` reads the hex `fill`, `stroke` and `stop-color` values, discards pure white and pure black, and picks:
- **primary**: the darkest fill/stroke color;
- **accent**: the most saturated of the rest.

It only changes `primaryColor` and `accentColor`; the rest of `brand.config.json` is kept.

## Images

An image relative to the `.md` file (`![x](img/a.png)` inside `docs/`) is served as `/files/docs/img/a.png`. `/files/` only serves paths inside the project, and never `.json` or hidden files.
