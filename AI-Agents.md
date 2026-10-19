# AI Agents

mdocs is built so that an agent (Claude Code, claude.ai, Codex, Cursor, scripts) can run a documentation project without guessing. The recommended way to use it is as a **skill**.

## The skill

[`skills/mdocs/SKILL.md`](https://github.com/cristianino/md-docs-viewer/blob/master/skills/mdocs/SKILL.md) follows the [Agent Skills](https://code.claude.com/docs/en/skills) format. Its frontmatter has only `name`, `description` and `license`, the fields claude.ai accepts. It teaches the agent to:

1. find the binary: `bin/mdocs` inside the skill, then `mdocs` on the `PATH`, then `./mdocs` in the project;
2. understand the project with `mdocs context --json` and `mdocs check --json`, or create one with `mdocs init --yes`;
3. manage pages with `new`, `add`, `index`, `remove` and `delete` instead of editing `docs.config.json` by hand;
4. follow the Markdown rules (anchors, `[TOC]`, native vs. image diagrams);
5. produce the PDF, the draw.io file or the static site, and read `diagrams[].output` in the JSON;
6. report what changed, the `check` result and the generated files.

### Claude Code

```bash
mdocs skill install --global          # ~/.claude/skills/mdocs/SKILL.md → all your projects
mdocs skill install                   # .claude/skills/mdocs/SKILL.md   → this repository only (commit it)
mdocs skill install --dir <dir>       # <dir>/mdocs/SKILL.md
```

| Flag | Default | |
|---|---|---|
| `--global` | `false` | Install into `~/.claude/skills` |
| `--dir` | — | Another skills folder |
| `--force` | `false` | Replace an existing `SKILL.md` |
| `--with-binary` | `false` | Also copy the running executable to `bin/` inside the skill, so the agent finds it even if `mdocs` is not on the `PATH` |

Claude loads the skill when a request matches its description (writing, organizing, checking, publishing or exporting documentation). You can also call it with `/mdocs`. If Claude does not list a newly installed skill yet, start a new session.

### claude.ai

Requirements: Pro, Max, Team or Enterprise plan, with code execution enabled.

1. Download `mdocs-skill_<version>.zip` from the [latest release](https://github.com/cristianino/md-docs-viewer/releases). It contains `mdocs/SKILL.md` and `mdocs/bin/mdocs` for linux/amd64, the platform of claude.ai's code execution environment.
2. Upload it in **Settings → Capabilities → Skills → Upload skill**.

To build the zip yourself, run `mdocs skill zip --with-binary -o mdocs-skill.zip` with a linux/amd64 binary; the command warns if the binary is for another platform. Chrome is usually not available there, so `check`, `context`, `new`/`delete` and `export --no-pdf --no-drawio` work, but `build` does not.

### Other agents

- `mdocs init` writes an `AGENTS.md` with the same rules, which Codex, Cursor and others read automatically. `mdocs agents [--force] [--print]` regenerates it.
- `mdocs skill print` prints the full `SKILL.md` to paste into another tool's instructions.

## Recommended agent loop

```bash
mdocs context --json                    # 1. understand: docs, real headings/anchors, diagrams, issues
# 2. edit docs/*.md
mdocs new "New page" --position 2 --json   # 3. create a page (or mdocs index if you wrote the .md by hand)
mdocs delete <id> --yes --json             #    delete a page: check brokenLinks in the response
mdocs search "<text>" --json           #    find where a topic is already documented before writing it again
mdocs attach <file> --doc <id> --json   #    add a downloadable file (Postman collection, spec…)
mdocs check --json                      # 4. validate (exit 1 = errors)
mdocs build all --json                  # 5. build deliverables and see which diagrams are native or images
mdocs export -o site --json             # 6. (optional) static site to publish
```

Properties that make automation reliable:
- **No prompts:** `mdocs init --yes ...` and `mdocs delete --yes` never read stdin.
- **Clean JSON:** with `--json`, stdout carries only JSON and progress goes to stderr.
- **Stateless:** `build` starts and stops its own server, and `-C <dir>` works on another folder without `cd`.
- **Stable exit codes:** see [[Commands]].

## Example: `mdocs check --json`

```json
{
  "errors": 0,
  "issues": [
    { "level": "warning", "file": "docs/02-api.md", "doc": "api",
      "message": "ancla no encontrada: 01-introduccion.md#nada" }
  ],
  "ok": true,
  "warnings": 1
}
```

The CLI messages are currently in Spanish, but the JSON keys and `level` values are stable.
