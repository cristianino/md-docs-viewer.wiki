# Exportar PDF

Se genera con `mdocs build pdf` o con el botón **Descargar PDF** (`/pdf`). Formato A4, márgenes de 25 mm arriba y abajo y 20 mm a los lados.

## Qué trae

- **Portada** sin pie de página: logo, empresa, título, descripción, fecha y "Powered by" si está activo.
- **Índice** con cada documento y sus títulos `#` y `##`, con enlace y **número de página**.
- **Marcadores** (outline): nivel 1 = documento, debajo los títulos del Markdown. El visor abre el panel de marcadores al abrir el archivo.
- **Pie** en cada página excepto la portada: `Empresa · Título` y `página / total`.
- **Etiquetas de página**: la portada se llama "Portada" y el resto se numera 1, 2, 3…, igual que el pie. Así el número que muestra el visor coincide con el impreso.
- **Enlaces internos**: `[x](02-guia.md#paso-1)` lleva a esa sección dentro del PDF, y cada cabecera de sección tiene un enlace "↑ Índice".
- **PDF etiquetado** (tagged), lo que mejora la accesibilidad, y título del documento en los metadatos.
- Los títulos no quedan solos al final de una página, y los diagramas muy altos se reducen para caber en una.

## Cómo se arma

1. Chrome abre `/print?part=body` (índice + documentos) y espera a que Mermaid termine.
2. Primera impresión con `generateDocumentOutline`. El paquete `internal/pdfnav` lee los marcadores y obtiene la página de cada título.
3. Escribe esos números en el índice y vuelve a imprimir. El índice reserva espacio fijo para los números, así que la paginación no cambia entre pasadas.
4. Imprime `/print?part=cover` sin márgenes ni pie.
5. Junta portada y cuerpo, y agrega `/PageMode /UseOutlines`, `/PageLabels` y `/ViewerPreferences`. Lo hace con una actualización incremental del PDF, sin dependencias externas.

Si el paso 2 falla (por ejemplo, con un Chrome sin outline), el PDF sale sin números en el índice. Si falla el paso 5, sale el cuerpo sin la portada separada. En ambos casos el error se muestra por stderr.

## Reglas para el contenido

- El primer `# ` de un documento se omite en el PDF si es igual a su `title`, porque la cabecera de la sección ya lo muestra.
- Dentro del PDF, los títulos del documento bajan un nivel (`#` → nivel 2 de los marcadores) y conservan su estilo visual.
- Las anclas tienen el prefijo del documento (`guia--paso-1`), así no chocan entre documentos.
