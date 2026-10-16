# Configuración

Todas las rutas son relativas a la carpeta del proyecto: la actual, o la que indiques con `-C <carpeta>`.

## brand.config.json

| Campo | Tipo | Default | Uso |
|---|---|---|---|
| `primaryColor` | string | `#1a202c` | Sidebar, cabeceras, títulos |
| `accentColor` | string | `#3182ce` | Enlaces, botones, bordes activos |
| `companyName` | string | `Mi Empresa` | Portada, pie del PDF, footer del visor |
| `docsTitle` | string | `Documentación` | Bajo el logo, portada, nombre de archivos |
| `description` | string | `""` | Portada del PDF y `<meta name="description">` |
| `docsYear` | string | año actual | Footer del visor |
| `poweredBy` | bool | `false` | Muestra "Powered by" en el visor y en la portada |
| `poweredByText` | string | `mdocs` | Texto de la atribución |
| `poweredByUrl` | string | repo de mdocs si no hay texto propio; vacío si lo hay | Enlace de la atribución |

Si el archivo no existe se usan los valores por defecto. Si el JSON es inválido, `serve` responde 500 y `check` lo reporta como error.

`mdocs init` lo crea preguntando empresa, título, descripción, año y "powered by", que viene en **no** por defecto. Los colores salen de `logo.svg`.

## docs.config.json

Es una lista ordenada. El orden de la lista es el orden en la barra lateral, en el índice y en el PDF.

```json
[
  { "id": "intro", "file": "docs/01-intro.md", "title": "Introducción", "subtitle": "Visión general" }
]
```

| Campo | Regla |
|---|---|
| `id` | Único. Es la URL `/doc/{id}` y el ancla `#doc-{id}` en el PDF. Conviene usar minúsculas y guiones (`check` avisa si no) |
| `file` | Ruta al `.md` relativa a la raíz del proyecto |
| `title` | Barra lateral, índice y cabecera de sección del PDF |
| `subtitle` | Opcional |

Para no editarlo a mano: `mdocs new`, `delete`, `add`, `index`, `remove` y `list` (ver [[Comandos]]).

## Logo y colores

`logo.svg` se sirve en `/logo.svg`. Si falta, se usa el logo embebido. `mdocs generate-styles` lee los colores `fill`, `stroke` y `stop-color` en hex, descarta el blanco y el negro puros, y elige:
- **primario**: el más oscuro de los colores de relleno o trazo
- **acento**: el más saturado del resto

Solo cambia `primaryColor` y `accentColor`; el resto de `brand.config.json` queda igual.

## Imágenes

Una imagen relativa al `.md` (`![x](img/a.png)` dentro de `docs/`) se sirve como `/files/docs/img/a.png`. `/files/` solo entrega rutas dentro del proyecto y nunca archivos `.json`.
