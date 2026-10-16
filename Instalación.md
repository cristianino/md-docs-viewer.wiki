# Instalación

## Compilar

Requiere Go 1.26 o superior.

```bash
git clone https://github.com/cristianino/md-docs-viewer.git
cd md-docs-viewer
go build -o mdocs .          # Linux / macOS
go build -o mdocs.exe .      # Windows
```

Para fijar la versión que muestra `mdocs --version`:

```bash
go build -ldflags "-X github.com/cristianino/mdocs/cmd/mdocs.Version=1.0.0" -o mdocs .
```

Los binarios no se versionan (`/mdocs` y `/mdocs.exe` están en `.gitignore`).

Lo que va embebido en el binario y no necesita archivos aparte:
- `mermaid.min.js` (10.9.3): el visor y el PDF funcionan sin internet.
- Las plantillas `page.gohtml`, `print.gohtml` y `mermaid-export.gohtml`.
- El logo por defecto y `AGENTS.md`.

## Chrome / Chromium

Solo se usa para `mdocs build` y para los botones **Descargar PDF** y **Descargar .drawio**. El visor (`mdocs serve`) no lo necesita.

Orden de búsqueda:
1. Flag global `--chrome <ruta>`
2. Variable de entorno `MDOCS_CHROME`
3. Detección automática de chromedp (`google-chrome`, `chromium`, `chrome` en el PATH y las rutas estándar de Windows y macOS)

```bash
# Windows (Git Bash)
export MDOCS_CHROME="/c/Program Files/Google/Chrome/Application/chrome.exe"
# Linux
mdocs build --chrome /usr/bin/chromium
```

Para los marcadores del PDF hace falta un Chrome reciente (de 2024 en adelante), que soporta `generateDocumentOutline`. Con una versión más antigua el PDF se genera igual, pero sin marcadores ni números de página en el índice.
