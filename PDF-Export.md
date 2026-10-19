# PDF Export

Built with `mdocs build pdf` or the **Descargar PDF** button (`/pdf`). A4 paper, with 25 mm top and bottom margins and 20 mm left and right margins.

## What it includes

- **Cover** without footer: logo, company, title, description, date, and "Powered by" if enabled.
- **Table of contents** listing each document with its `#` and `##` headings, each linked and with its **page number**.
- **Bookmarks** (outline): level 1 is the document, with the Markdown headings below it. The viewer opens the bookmarks panel when the file is opened.
- **Footer** on every page except the cover: `Company · Title` and `page / total`.
- **Page labels**: the cover is labeled "Portada" and the rest are numbered 1, 2, 3…, matching the footer, so the viewer's page number is the printed one.
- **Attachments**: files linked from the documents (for example a Postman collection) are embedded in the PDF and appear in the viewer's attachments panel. The page keeps the link text with `(adjunto: <name>)`. See [[Downloads]].
- **Internal links**: `[x](02-guia.md#paso-1)` jumps to that section inside the PDF, and every section header has a "↑ Índice" link.
- **Tagged PDF** for accessibility, with the document title in the metadata.
- Headings are never left alone at the bottom of a page, and very tall diagrams are scaled to fit one page.

## How it is built

1. Chrome opens `/print?part=body` (table of contents and documents) and waits for Mermaid to finish.
2. First print, with `generateDocumentOutline`. The `internal/pdfnav` package reads the bookmarks to learn each heading's page.
3. Those numbers are written into the table of contents and the page is printed again. The table of contents reserves fixed space for the numbers, so pagination does not change between passes.
4. `/print?part=cover` is printed without margins or footer.
5. Cover and body are merged, linked files are embedded (`/Names /EmbeddedFiles`, one `/Filespec` per file), and `/PageMode /UseOutlines`, `/PageLabels` and `/ViewerPreferences` are added. This is an incremental PDF update with no external dependencies.

If step 2 fails (for example with a Chrome without outline support), the PDF is produced without page numbers in the table of contents. If step 5 fails, the body is returned without the separate cover. Either way, the error is printed to stderr.

## Content rules

- A document's first `# ` heading is dropped in the PDF when it equals its `title`, since the section header already shows it.
- Inside the PDF, document headings move down one level (`#` becomes bookmark level 2) and keep their visual style.
- Anchors are prefixed with the document id (`guia--paso-1`), so they never collide across documents.
