# Despliegue

Hay dos formas de publicar la documentación:

| | Sitio estático (`mdocs export`) | Servidor (`mdocs serve`) |
|---|---|---|
| Dónde | S3 + CloudFront, GitHub Pages, Netlify, Cloudflare Pages, nginx | VPS, Docker, Kubernetes, AWS Lambda |
| Chrome en el servidor | No: solo al exportar, en tu equipo o en CI | Solo con `--exports live` |
| Cambios en los `.md` | Volver a exportar | Se ven al instante (relee en cada request) |
| PDF y `.drawio` | Ya generados en `descargas/` | `live`: al pedirlos · `static`: desde `dist/` · `off`: sin botones |

## Configuración del servidor

Cada opción se puede dar por flag o por variable de entorno. Si das las dos, gana el flag.

| Flag | Variable | Default | Uso |
|---|---|---|---|
| `--host` | `MDOCS_HOST` | `""` (todas) | `127.0.0.1` detrás de un proxy; `0.0.0.0` en contenedores |
| `-p, --port` | `PORT` | `3000` | |
| `--base-path` | `MDOCS_BASE_PATH` | `""` | Prefijo, p. ej. `/docs`. Se normaliza: `docs/` → `/docs` |
| `--exports` | `MDOCS_EXPORTS` | `live` | `live`, `static` u `off` |
| `--dist` | `MDOCS_DIST` | `dist` | Carpeta donde `static` busca el `.pdf` y el `.drawio` más recientes |
| `--chrome` (global) | `MDOCS_CHROME` | detección automática | Ejecutable de Chrome |
| | `MDOCS_NO_SANDBOX=1` | se activa solo si corre como root | Chrome sin sandbox (contenedores sin user namespaces) |

Comportamiento:
- **`/healthz`** responde `200 ok`, también fuera de `--base-path`. Sirve para balanceadores, el `HEALTHCHECK` de Docker y el readiness de Lambda Web Adapter. `mdocs healthcheck` lo consulta y sale con 0 o 1.
- **Con `--base-path /docs`**: `/docs` redirige a `/docs/`, que redirige al primer documento. Todo lo que esté fuera de `/docs/` responde 404, excepto `/healthz`. Todas las URLs del HTML, del PDF y del export de draw.io llevan el prefijo.
- **`--exports live`**: se genera un archivo a la vez, así varias peticiones juntas no lanzan varios Chrome. El resultado se guarda en memoria hasta que cambie algún archivo del proyecto: configs, `.md`, `docs/`, `templates/` o `logo.svg`.
- **Al arrancar en Linux** avisa si no encuentra Chrome y `--exports` está en `live`.
- **Cabeceras** en todas las respuestas: `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: strict-origin-when-cross-origin`.
- **`/files/`** solo sirve archivos dentro del proyecto, nunca `.json` ni archivos ocultos.
- **`SIGINT`/`SIGTERM`** detienen el servidor limpiamente: espera hasta 10 s a que terminen las peticiones en curso. Timeouts: 10 s para leer cabeceras y 120 s de conexión inactiva.

## Sitio estático: `mdocs export`

```bash
mdocs export -o site --base-path /docs      # Chrome solo aquí
mdocs export --no-pdf --no-drawio           # sin Chrome
```

| Flag | Default | |
|---|---|---|
| `-o, --out` | `site` | Carpeta de salida |
| `--base-path` | `MDOCS_BASE_PATH` o `""` | Ruta donde se publicará |
| `--no-pdf`, `--no-drawio` | `false` | Omitir las descargas (y sus botones) |
| `--mode` | `auto` | Exportación draw.io |
| `--json` | `false` | `{out, basePath, pages, files, pdf, drawio, diagrams, warnings}` |

Estructura: `index.html` (redirige al primer documento), `doc/{id}/index.html`, `indice/index.html`, `descargas/`, `assets/mermaid.min.js`, `logo.svg`, `files/` (solo las imágenes que usan los documentos) y `404.html`. Los enlaces terminan en `/` (`/docs/doc/guia/`), así funcionan sin reglas extra en S3 (website), GitHub Pages, Netlify y nginx.

### GitHub Pages

Copia [`deploy/github-pages.yml`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/github-pages.yml) a `.github/workflows/docs.yml` en el repo de tu documentación y activa Pages con *Source: GitHub Actions*. El workflow compila mdocs, corre `mdocs check` y exporta con `--base-path /<nombre-del-repo>`.

### S3 + CloudFront

```bash
mdocs export -o site
aws s3 sync site s3://mi-bucket --delete
```
- **Con el endpoint *website* de S3:** configura `index.html` como documento índice y `404.html` como documento de error.
- **Con CloudFront sobre el endpoint REST (OAC):** agrega una CloudFront Function que reescriba las URIs que terminan en `/` a `.../index.html`.

### nginx

Ver la opción B de [`deploy/nginx.conf`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/nginx.conf).

## VPS sin Docker

```bash
mdocs serve --host 127.0.0.1 --port 8080 --base-path /docs
```
- Proxy: opción A de [`deploy/nginx.conf`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/nginx.conf). Usa `proxy_read_timeout 120s`, porque el primer PDF puede tardar.
- Servicio: [`deploy/mdocs.service`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/mdocs.service), un systemd endurecido con acceso de solo lectura a la documentación.
- Para generar en vivo, instala Chromium (`apt install chromium`). Si no lo quieres en el servidor, corre `mdocs build` antes de cada despliegue y usa `--exports static`.

## Docker

```bash
docker build -t mdocs .                       # completa, con Chromium
docker build -t mdocs:slim --target slim .    # distroless, sin Chrome (~20 MB)
docker run -p 8080:8080 -v "$PWD:/work:ro" mdocs
```

| Imagen | Base | Usuario | Default |
|---|---|---|---|
| `mdocs` | `debian:bookworm-slim` + `chromium` | `mdocs` (uid 10001) | `serve` en `0.0.0.0:8080`, `exports=live`, `MDOCS_NO_SANDBOX=1` |
| `mdocs:slim` | `distroless/static-debian12:nonroot` | `nonroot` | `serve` en `0.0.0.0:8080`, `exports=static` |

Las dos traen `HEALTHCHECK` con `mdocs healthcheck`. Ejemplo con compose: [`deploy/docker-compose.yml`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/docker-compose.yml). Ahí el puerto queda solo en `127.0.0.1` para el proxy, y se asigna `shm_size` para Chrome.

## AWS Lambda

Chrome dentro de Lambda es pesado y lento en frío, así que el PDF y el `.drawio` se generan en CI y Lambda los sirve en modo `static`:

```bash
docker build -t mdocs:slim --target slim /ruta/a/md-docs-viewer
cd mi-documentacion && mdocs build             # genera dist/
docker build -f deploy/lambda/Dockerfile -t mis-docs-lambda .
# subir a ECR y crear la función con la imagen; exponer con Function URL o API Gateway
```

[`deploy/lambda/Dockerfile`](https://github.com/cristianino/md-docs-viewer/blob/master/deploy/lambda/Dockerfile) agrega [AWS Lambda Web Adapter](https://github.com/awslabs/aws-lambda-web-adapter) 0.9.1 a la imagen `slim`, con `PORT=8080` y readiness en `/healthz`. Si la función se publica bajo un prefijo (stage de API Gateway REST o mapeo de dominio), fija `MDOCS_BASE_PATH` con ese prefijo.

Si no necesitas un servidor, lo más simple y barato es el sitio estático en S3 + CloudFront.

> Los Dockerfiles y la configuración de Lambda siguen la documentación oficial de cada imagen, pero no se probaron con un build real. El binario, el modo `static`, `--base-path`, `/healthz` y `export` sí están probados.
