# Viewer

## Navigation

| Element | Where | Details |
|---|---|---|
| Sidebar | left | Search box, documents in `docs.config.json` order, the **Índice general** link, and the download buttons. The buttons are hidden with `--exports off` or in an export without PDF/draw.io |
| Search | top of the sidebar | Results by document title, then headings, then content. `/` or `Ctrl+K` to focus. See [[Search]] |
| Downloads | inside the `.md` | Relative links to non-`.md` files become download buttons. See [[Downloads]] |
| General index | `/indice` | Every document with its `##` and `###` headings in two columns, plus a filter that searches titles and subtitles |
| "On this page" | button at the top right | `##` and `###` headings of the current document. Only shown when there are two or more |
| `[TOC]` | inside the `.md` | The document's table of contents, on the web and in the PDF |

### "On this page" (*En esta página*)

- Starts **collapsed**. It opens with the button or the `t` key, and closes with `Esc`.
- The choice is remembered in the browser (`localStorage`, key `mdocs.onpage.open`).
- Highlights the section being read.
- From 1280 px wide, opening it narrows the content instead of covering it. On smaller screens it floats over the content and closes when you tap outside or pick a heading.
- It is not printed.

### The [TOC] marker

Write `[TOC]` or `[[TOC]]`, case-insensitive, on a line of its own. It is replaced by a nested list of the `##` and `###` headings, without the main `#`. Inside a code block it is left untouched.

```markdown
# Guide

[TOC]

## Step 1
...
```

## URLs

| Path | Content |
|---|---|
| `/` | Redirects to the first document |
| `/doc/{id}` | Document |
| `/indice` | General index |
| `/pdf`, `/drawio[?mode=image]` | Downloads (see [[Deployment]] for `--exports`) |
| `/healthz` | `ok` |
| `/files/...` | Project images and linked downloads (`.json` only if a document links it; `?download` forces the download). See [[Downloads]] |
| `/search.json` | Search index. See [[Search]] |
| `/print`, `/mermaid-export` | Internal pages Chrome uses to build the PDF and the draw.io file |

With `--base-path`, every path gets the prefix, except `/healthz`.
