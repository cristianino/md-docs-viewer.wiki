# Downloads

Any file in the project can be offered for download from a document: a Postman collection, an OpenAPI spec, a SQL script, a `.zip` with examples… Link it with a normal Markdown link, relative to the `.md`:

```markdown
## Downloads

- [Postman collection](files/api.postman_collection.json)
- [Database schema](../assets/schema.sql)
```

The fastest way is `mdocs attach`, which copies the file into the project and writes the link for you:

```bash
mdocs attach ~/Downloads/api.postman_collection.json --doc api --title "Postman collection"
```

See [[Commands]] (`mdocs attach`).

## Which links become downloads

A link is a download when it is **relative**, points to a file that is **not** a `.md`, and stays **inside** the project folder. These are left as they are:

| Link | Why |
|---|---|
| `https://…`, `mailto:…`, `//cdn…` | external |
| `02-guia.md#paso`, `/doc/guia` | link between documents |
| `#section` | anchor in the same page |
| `/files/x.pdf`, `/anything` | absolute path: you manage it |
| `../../outside.json` | leaves the project |
| `.env`, `files/.secret/a.txt` | hidden file or folder: never published |

Images (`![x](img.png)`) keep working as before; they are not downloads.

## How it looks in each output

| Output | Result |
|---|---|
| Viewer (`serve`) | A button with a download icon and the extension (`JSON`), served from `/files/<path>` with the `download` attribute, so the browser saves it instead of opening it |
| Static site (`export`) | The file is copied to `files/<path>` and listed in the `downloads` field of `--json` |
| PDF (`build pdf`, `/pdf`) | The file is **embedded in the PDF** as an attachment (paperclip / attachments panel of the PDF viewer). The link text stays in the page, followed by `(adjunto: <name>)` |

### PDF attachments

- The attachment name is the file name. If two linked files share a name, the second one is renamed `name-2.ext`.
- Files larger than **25 MB** are not embedded (a message goes to stderr) and the page shows only the link text, without the note. The same happens with links to files that do not exist.
- The MIME type is taken from the extension (`.json` → `application/json`).
- Each file is embedded once even if several documents link it.

## Security

`/files/` only serves paths inside the project and never paths with a hidden segment (`.env`, `.git/…`). **`.json` files are served only if a document links to them**, so `brand.config.json`, `docs.config.json` or any other JSON in the folder is not exposed by accident. `mdocs export` follows the same rule when it copies files.

Adding `?download` to a `/files/` URL forces `Content-Disposition: attachment`, which is useful for links shared outside the viewer.

## Checks

`mdocs check` warns about links to files that do not exist (`archivo descargable no encontrado`). `mdocs context` lists each document's downloads (`files` in JSON).
