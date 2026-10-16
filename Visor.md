# Visor

## Navegación

| Elemento | Dónde | Detalle |
|---|---|---|
| Barra lateral | izquierda | Documentos en el orden de `docs.config.json`, el enlace **Índice general** y los botones de descarga, que se ocultan con `--exports off` o en un export sin PDF ni draw.io |
| Índice general | `/indice` | Todos los documentos con sus títulos `##` y `###`, en dos columnas, con un filtro que busca en títulos y subtítulos |
| «En esta página» | botón arriba a la derecha | Títulos `##` y `###` del documento actual. Solo aparece si hay dos o más |
| `[TOC]` | dentro del `.md` | Tabla de contenido del documento, en la web y en el PDF |

### «En esta página»

- Arranca **retraído**. Se abre con el botón o con la tecla `t`, y se cierra con `Esc`.
- La preferencia se guarda en el navegador (`localStorage`, clave `mdocs.onpage.open`).
- Resalta la sección que se está leyendo.
- Desde 1280 px de ancho, al abrirlo el contenido se angosta para no quedar tapado. En pantallas más chicas flota sobre el contenido y se cierra al tocar fuera o al elegir un título.
- No se imprime.

### Marcador [TOC]

Se escribe en una línea sola, como un párrafo propio: `[TOC]` o `[[TOC]]`, sin importar mayúsculas. Se reemplaza por una lista anidada de los títulos `##` y `###`, sin el `#` principal. Dentro de un bloque de código no se reemplaza.

```markdown
# Guía

[TOC]

## Paso 1
...
```

## URLs

| Ruta | Contenido |
|---|---|
| `/` | Redirige al primer documento |
| `/doc/{id}` | Documento |
| `/indice` | Índice general |
| `/pdf`, `/drawio[?mode=image]` | Descargas (ver [[Despliegue]] para `--exports`) |
| `/healthz` | `ok` |
| `/files/...` | Imágenes del proyecto |
| `/print`, `/mermaid-export` | Páginas internas que usa Chrome para generar el PDF y el draw.io |

Con `--base-path`, todas las rutas llevan el prefijo, excepto `/healthz`.
