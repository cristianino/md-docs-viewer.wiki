# Search

The viewer has a search box at the top of the sidebar. It works the same with `mdocs serve` and in a static site from `mdocs export`, because the search runs in the browser over an index file.

## Result hierarchy

Results are grouped in three levels, always in this order:

| Level | Group in the viewer | `kind` in JSON | Matches when… |
|---|---|---|---|
| 1 | **Documentos** | `title` | the document `title` or `subtitle` (from `docs.config.json`) matches |
| 2 | **Secciones** | `heading` | a heading inside the document (`##`, `###`…) matches. The `# ` heading equal to the document title is skipped, since level 1 already covers it |
| 3 | **Contenido** | `content` | the text of a section (heading + body) matches. Sections already listed in level 2 are not repeated |

Inside each level, results are sorted by match quality and then by position in the documentation:

1. the field is exactly the query;
2. the query starts a word;
3. the query appears inside a word;
4. all the words appear, but not together.

## Matching rules

- Case-insensitive and accent-insensitive: `autenticacion` finds `Autenticación`.
- Several words: **all** of them must appear in the same field (document title, heading, or section). `errores 401` finds the `### Errores` section whose body mentions `401`.
- Not indexed: Mermaid blocks, raw HTML and the `[TOC]` marker. Code blocks are indexed.
- The viewer shows up to 8 documents, 12 sections and 20 content results, and says how many more there are.

## Keyboard

| Key | Action |
|---|---|
| `/` or `Ctrl+K` / `Cmd+K` | Focus the search box (outside other inputs) |
| `↑` `↓` | Move through the results |
| `Enter` | Open the selected result |
| `Esc` | Clear the box; press it again to leave it |

## Highlighting

Opening a result goes to `/doc/{id}?q=<query>#<anchor>`. The page marks every word of the query (words of two or more letters) and, when there is no anchor, scrolls to the first match. `Esc` removes the marks. The `q` parameter can also be used in links you write by hand.

## Index file

| Where | Path |
|---|---|
| `mdocs serve` | `/search.json` (built on every request, `Cache-Control: no-cache`) |
| `mdocs export` | `search.json` at the root of the site |

Format:

```json
{"docs": [
  {"id": "api", "title": "API Guide", "subtitle": "REST endpoints",
   "sections": [{"h": "Authentication", "a": "authentication", "l": 2, "t": "Every request uses a Bearer token…"}]}
]}
```

`h` heading text, `a` anchor, `l` heading level, `t` plain text of the section. A section without `h` is the text before the first heading.

## From the CLI

`mdocs search` uses the same rules. See [[Commands]] (`mdocs search`).

```bash
mdocs search postman
mdocs search "variables de entorno" --json --limit 5
```
