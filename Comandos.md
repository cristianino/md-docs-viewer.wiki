# Comandos

Flags globales para todos los comandos:

| Flag | Default | Efecto |
|---|---|---|
| `-C, --dir <carpeta>` | carpeta actual | Hace `chdir` antes de ejecutar |
| `--chrome <ruta>` | `MDOCS_CHROME` o detección automática | Ejecutable de Chrome/Chromium |
| `--version` | | Muestra la versión |

Códigos de salida: `0` cuando todo va bien, `1` cuando `check` encuentra errores (o warnings con `--strict`), y `2` cuando falla un comando o los argumentos son inválidos. Con `--json`, el progreso sale por stderr y stdout queda solo con el JSON.

---

## mdocs init [carpeta]

Crea un proyecto. Crea la carpeta si no existe.

| Flag | Default | |
|---|---|---|
| `--company` | `Mi Empresa` | |
| `--title` | `Documentación` | |
| `--description` | vacío | |
| `--year` | año actual | |
| `--powered-by` | `false` | |
| `--powered-by-text` | `mdocs` | Solo si `--powered-by` |
| `--powered-by-url` | vacío | Solo si `--powered-by` |
| `-y, --yes` | `false` | No pregunta nada: usa los flags y los valores por defecto |
| `--force` | `false` | Sobrescribe las dos configs si ya existen |
| `--no-sample` | `false` | No crea `docs/01-introduccion.md` (la lista queda `[]`) |
| `--no-agents` | `false` | No crea `AGENTS.md` |

Sin `--yes` pregunta solo los campos que no pasaste por flag. Si stdin no es una terminal, lee las respuestas línea por línea, y una línea vacía equivale al valor por defecto.

**Escribe:** `brand.config.json` y `docs.config.json`. Si ya existe alguno, falla salvo que uses `--force`.
**Crea solo si faltan:** `logo.svg`, `docs/01-introduccion.md`, `AGENTS.md` y `.gitignore` (con `dist/`).
**Colores:** si ya hay un `logo.svg`, toma sus colores. Si no, toma los del logo por defecto.

## mdocs serve

| Flag | Variable | Default |
|---|---|---|
| `--host` | `MDOCS_HOST` | `""` (todas las interfaces) |
| `-p, --port` | `PORT` | `3000` |
| `--base-path` | `MDOCS_BASE_PATH` | `""` |
| `--exports` | `MDOCS_EXPORTS` | `live` (`static`, `off`) |
| `--dist` | `MDOCS_DIST` | `dist` |

Si das flag y variable, gana el flag. Relee los `.md`, las configs y las plantillas en cada request, así que no hace falta reiniciar. Rutas en [[Visor]]; modos de exportación, caché, `/healthz` y cierre limpio en [[Despliegue]].

## mdocs export

Genera un sitio estático con el PDF y el `.drawio` ya incluidos. Flags y estructura en [[Despliegue]].

## mdocs healthcheck

`GET http://127.0.0.1:$PORT/healthz` (o `--url`). Sale con 0 si responde 200 y con 1 si no. Sirve para el `HEALTHCHECK` de Docker en imágenes sin curl.

## mdocs build [pdf|drawio|all]

Arranca un servidor temporal en `127.0.0.1:<puerto libre>`, genera los archivos con Chrome headless y lo detiene. No necesita `serve`.

| Flag | Default | |
|---|---|---|
| `-o, --out` | `dist` | Carpeta de salida. Con un solo objetivo, también acepta una ruta que termine en `.pdf` o `.drawio` |
| `--mode` | `auto` | `auto`: formas nativas cuando el tipo lo permite. `image`: todo como imagen |
| `--json` | `false` | Imprime `[{target, file, bytes, diagrams:[{doc,index,type,output}]}]` |

El objetivo por defecto es `all`. Si no hay diagramas, `all` omite el `.drawio` con un aviso, mientras que `drawio` falla. Los nombres son `{empresa}-{titulo}-{AAAA-MM-DD}.pdf` y `{empresa}-{titulo}-diagramas-{AAAA-MM-DD}.drawio`, sin tildes y en minúsculas.

## mdocs add <archivo.md>

Registra un documento en `docs.config.json`. Si el archivo no existe, lo crea con `# {title}`.

| Flag | Default |
|---|---|
| `--id` | Nombre del archivo sin número inicial ni extensión (`02-guia.md` → `guia`) |
| `--title` | Primer `# ` del archivo; si no hay, el id con mayúscula inicial |
| `--subtitle` | vacío |
| `--position` | `0` = al final; `1` = primero |

Falla si el archivo ya está registrado o si el id ya existe.

## mdocs remove <id>  (alias `rm`)

Quita la entrada de `docs.config.json`. **No borra** el `.md`.

## mdocs list  (alias `ls`)

Imprime `posición id título archivo`. Marca con `!` los archivos que no existen. Con `--json` imprime la lista tal cual está en la config.

## mdocs check

| Nivel | Qué detecta |
|---|---|
| error | Config inválida, id vacío o duplicado, archivo que no se puede leer |
| warning | `brand.config.json` ausente, lista vacía, id con caracteres que no sirven en una URL, documento sin título, enlace a un `.md` no registrado, ancla inexistente, imagen faltante, `.md` sin registrar dentro de `docs/` |

Los enlaces dentro de bloques de código no se revisan. Con `--strict`, los warnings también hacen que salga con código 1. Con `--json` imprime `{ok, errors, warnings, issues:[{level,file,doc,message}]}`.

## mdocs context

Resume el proyecto: datos de marca, documentos con archivo, palabras, títulos y anclas (`#id`), diagramas con su tipo y cómo se exportan, archivos sin registrar y problemas. Sale en Markdown por defecto o en JSON con `--json`. Ver [[Guía para IAs]].

## mdocs agents

Escribe `AGENTS.md` (ver [[Guía para IAs]]).

| Flag | |
|---|---|
| `--force` | Sobrescribe si existe |
| `--print` | Lo imprime por stdout sin escribir el archivo |

## mdocs generate-styles

Lee `logo.svg` y actualiza `primaryColor` y `accentColor` en `brand.config.json` (ver [[Configuración]]).
