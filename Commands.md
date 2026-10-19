# Commands

Global flags for every command:

| Flag | Default | Effect |
|---|---|---|
| `-C, --dir <dir>` | current folder | `chdir` before running |
| `--chrome <path>` | `MDOCS_CHROME` or auto-detection | Chrome/Chromium executable |
| `--version` | | Print the version |

Exit codes: `0` on success; `1` when `check` finds errors (or warnings with `--strict`); `2` when a command fails or the arguments are invalid. With `--json`, progress goes to stderr and stdout carries only the JSON.

---

## mdocs init [dir]

Creates a project, and the folder if it does not exist.

| Flag | Default | |
|---|---|---|
| `--company` | `Mi Empresa` | |
| `--title` | `Documentación` | |
| `--description` | empty | |
| `--year` | current year | |
| `--powered-by` | `false` | |
| `--powered-by-text` | `mdocs` | Only with `--powered-by` |
| `--powered-by-url` | empty | Only with `--powered-by` |
| `-y, --yes` | `false` | No prompts: use the flags and the defaults |
| `--force` | `false` | Overwrite both configs if they exist |
| `--no-sample` | `false` | Do not create `docs/01-introduccion.md` (the list stays `[]`) |
| `--no-agents` | `false` | Do not create `AGENTS.md` |

Without `--yes`, it asks only for the fields you did not pass as flags. If stdin is not a terminal it reads the answers line by line, and an empty line means the default.

- **Writes** `brand.config.json` and `docs.config.json`. If either already exists, it fails unless you pass `--force`.
- **Creates only if missing:** `logo.svg`, `docs/01-introduccion.md`, `AGENTS.md` and a `.gitignore` with `dist/` and `site/`.
- **Colors** come from the existing `logo.svg`, or from the default logo if there is none.

## mdocs serve

| Flag | Variable | Default |
|---|---|---|
| `--host` | `MDOCS_HOST` | `""` (all interfaces) |
| `-p, --port` | `PORT` | `3000` |
| `--base-path` | `MDOCS_BASE_PATH` | `""` |
| `--exports` | `MDOCS_EXPORTS` | `live` (also `static`, `off`) |
| `--dist` | `MDOCS_DIST` | `dist` |

When both a flag and a variable are set, the flag wins. It re-reads the `.md` files, the configs and the templates on every request, so no restart is needed. Routes are listed in [[Viewer]]. Export modes, caching, `/healthz` and graceful shutdown are covered in [[Deployment]].

## mdocs build [pdf|drawio|all]

Starts a temporary server on `127.0.0.1:<free port>`, generates the files with headless Chrome and stops it. It does not need `serve`.

| Flag | Default | |
|---|---|---|
| `-o, --out` | `dist` | Output folder. With a single target, also accepts a path ending in `.pdf` or `.drawio` |
| `--mode` | `auto` | `auto`: native shapes when the type allows it; `image`: everything as images |
| `--json` | `false` | Prints `[{target, file, bytes, diagrams:[{doc,index,type,output}]}]` |

The default target is `all`. When there are no diagrams, `all` skips the `.drawio` with a notice, while `drawio` fails. File names are `{company}-{title}-{YYYY-MM-DD}.pdf` and `{company}-{title}-diagramas-{YYYY-MM-DD}.drawio`, lowercase and without accents.

## mdocs export

Generates a static site with the PDF and the `.drawio` included. Flags and folder layout are in [[Deployment]].

## Page management

| I want to… | Command | Touches the `.md` | Touches `docs.config.json` |
|---|---|---|---|
| Create a new page | `mdocs new "<title>"` | creates | adds |
| Register an existing `.md` | `mdocs add <file.md>` | creates it only if missing | adds |
| Register every loose `.md` | `mdocs index` | — | adds |
| Clean up entries without a file | `mdocs index --prune` | — | removes |
| Unlist without deleting | `mdocs remove <id>` | — | removes |
| Delete the page | `mdocs delete <id>` | **deletes** | removes |
| Add a downloadable file | `mdocs attach <file> --doc <id>` | appends a link under `## Descargas` | — |

## mdocs new "&lt;title&gt;"

Creates the `.md` with `# {title}`, the subtitle as the first paragraph and a `## Contenido` section, and registers it.

| Flag | Default |
|---|---|
| `--file` | `{dir}/NN-{slug}.md`, where NN is the highest leading number of the `.md` files in `--dir` plus 1, two digits |
| `--dir` | `docs` |
| `--id` | the title slug without accents (`Guía rápida` → `guia-rapida`); `-2`, `-3`… is appended if it exists |
| `--subtitle` | empty |
| `--position` | `0` = last; `1` = first |
| `--json` | `{action:"created", doc, position}` |

It fails if the file already exists (use `add`), if `--id` is taken, if `--file` does not end in `.md`, or if it points outside the project folder. If the index cannot be saved, the new `.md` is removed so no orphan file is left behind.

## mdocs delete &lt;id&gt;  (alias `del`)

Removes the entry from the index and deletes the `.md`.

| Flag | Default | |
|---|---|---|
| `-y, --yes` | `false` | Do not ask for confirmation |
| `--keep-file` | `false` | Keep the file (same as `remove`) |
| `--json` | `false` | `{action:"deleted", doc, fileDeleted, brokenLinks:[{from,file,link}]}` |

Before deleting, it shows the file and the links from other documents that point to it, by `.md` path or by `/doc/{id}`, because they will break. Then it asks `[s/N]`. Any answer other than `s`/`sí`/`y` cancels and exits with code 2. It only deletes files inside the project folder and never deletes the images a document uses. If the `.md` no longer exists, it only removes the entry.

## mdocs add &lt;file.md&gt;

Registers an existing document in `docs.config.json`. If the file does not exist, it creates it with `# {title}`.

| Flag | Default |
|---|---|
| `--id` | file name without leading number, extension or accents (`02-Guía.md` → `guia`) |
| `--title` | first `# ` heading of the file; if there is none, the id with a capital first letter |
| `--subtitle` | empty |
| `--position` | `0` = last; `1` = first |

It fails if the file is already registered or the id already exists.

## mdocs index

Looks for unregistered `.md` files in `--dir` (recursively, alphabetically, skipping hidden folders) and appends them, with id and title derived as in `add`. Repeated ids get `-2`, `-3`…

| Flag | Default | |
|---|---|---|
| `--dir` | `docs` | Folder to scan |
| `--prune` | `false` | Also remove entries whose file no longer exists |
| `--dry-run` | `false` | Print `+`/`-` without writing |
| `--json` | `false` | `{added:[…], removed:[…], dryRun}` |

## mdocs remove &lt;id&gt;  (alias `rm`)

Removes the entry from `docs.config.json`. It does **not** delete the `.md`.

## mdocs list  (alias `ls`)

Prints `position id title file`, marking missing files with `!`. With `--json` it prints the list as stored in the config.

## mdocs check

| Level | What it detects |
|---|---|
| error | Invalid config, empty or duplicate id, unreadable file |
| warning | Missing `brand.config.json`, empty list, id with characters that are not URL-safe, document without title, link to an unregistered `.md`, missing anchor, missing image, missing downloadable file, unregistered `.md` inside `docs/` |

Links inside code blocks are ignored. With `--strict`, warnings also exit with code 1. With `--json` it prints `{ok, errors, warnings, issues:[{level,file,doc,message}]}`.

## mdocs search &lt;text…&gt;

Searches like the viewer's search box (see [[Search]]): first documents whose title or subtitle matches, then headings, then content. Case- and accent-insensitive; with several words, all must appear.

| Flag | Default | |
|---|---|---|
| `--limit` | `20` | Maximum results; `0` = all |
| `--json` | `false` | `{query, count, hits:[{tier, kind, docId, docTitle, heading, anchor, level, snippet}]}` |

`tier` is `1` (title), `2` (heading) or `3` (content), and `kind` is `title`, `heading` or `content`. Link a result with `/doc/{docId}#{anchor}` or, from another `.md`, `{file}#{anchor}`. Exit code is 0 even without results.

## mdocs attach &lt;file&gt;

Adds a downloadable file (see [[Downloads]]).

1. If the file is outside the project (or given as an absolute path), it is copied to `--dir`. If a file with the same name and content is already there, it is reused; if the content differs, the command fails.
2. With `--doc`, a `- [title](path)` line is appended to that document under `## Descargas` (the section is created at the end if missing). If the document already links that path, nothing is written.
3. Without `--doc`, it prints the Markdown link, relative to the project root.

| Flag | Default | |
|---|---|---|
| `--doc` | — | Document id to add the link to |
| `--title` | file name | Link text |
| `--dir` | `docs/files` | Where external files are copied |
| `--json` | `false` | `{file, copied, size, markdown, doc, linked}` |

Folders and paths with hidden segments (`.something`) are rejected.

## mdocs context

Summarizes the project for an agent: brand data; each document with its file, word count, headings and anchors (`#id`), downloadable files (`files`); diagrams with their type and how they export; unregistered files; and issues. Markdown by default, JSON with `--json`. See [[AI Agents]].

## mdocs agents

Writes `AGENTS.md` (see [[AI Agents]]).

| Flag | |
|---|---|
| `--force` | Overwrite if it exists |
| `--print` | Print to stdout without writing |

## mdocs skill

| Subcommand | |
|---|---|
| `skill install [--global] [--dir] [--force] [--with-binary]` | Installs `SKILL.md` for Claude Code |
| `skill zip [-o mdocs-skill.zip] [--with-binary]` | Builds the zip for claude.ai |
| `skill print` | Prints `SKILL.md` |

Details are in [[AI Agents]].

## mdocs healthcheck

`GET http://127.0.0.1:$PORT/healthz` (or `--url`). It exits with 0 on HTTP 200 and with 1 otherwise. It is meant for Docker's `HEALTHCHECK` in images without curl.

## mdocs generate-styles

Reads `logo.svg` and updates `primaryColor` and `accentColor` in `brand.config.json` (see [[Configuration]]).
