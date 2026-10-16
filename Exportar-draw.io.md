# Exportar draw.io

Se genera con `mdocs build drawio [--mode auto|image]` o desde `/drawio?mode=...`. El resultado es un `.drawio` con **una página por diagrama Mermaid**, llamada `{título del documento} #{n}`.

## Modo auto (por defecto)

Mermaid dibuja el diagrama en Chrome. Del SVG resultante se leen la posición y el tamaño reales de cada elemento, y se convierten en celdas nativas de draw.io con el mismo layout.

| Tipo Mermaid | Resultado | Detalle |
|---|---|---|
| `flowchart` / `graph` | **Nativo** | Nodos con su forma, aristas conectadas a los nodos (al mover un nodo, la flecha lo sigue), etiquetas, subgrafos, punteadas y gruesas, colores de `classDef`/`style` |
| `sequenceDiagram` | **Nativo** | Participantes, líneas de vida, mensajes sólidos y punteados con flecha, auto-mensajes, notas, activaciones, bloques `loop`/`alt` |
| `stateDiagram` / `stateDiagram-v2` | **Nativo** | Estados, inicio y fin, transiciones con etiqueta |
| `classDiagram` | **Nativo** | Clase con el nombre en negrita, separador y miembros; relaciones con etiqueta |
| `pie`, `gantt`, `erDiagram`, `journey`, `mindmap`, `timeline`, `gitGraph`, … | **Imagen** | PNG embebido, con una nota en la página que indica el tipo |
| Diagrama con error de sintaxis | **Código** | El código Mermaid queda en un cuadro de texto |

Equivalencia de formas en flowchart:

| Mermaid | draw.io |
|---|---|
| `A[x]` | rectángulo |
| `A(x)` | rectángulo redondeado |
| `A([x])` | stadium (`arcSize=50`) |
| `A[[x]]` | `process` |
| `A[(x)]` | `cylinder3` |
| `A((x))` / `A(((x)))` | elipse / doble elipse |
| `A{x}` | rombo |
| `A{{x}}` | hexágono |
| `A[/x/]` / `A[\x\]` | paralelogramo |
| `A[/x\]` / `A[\x/]` | trapecio / trapecio invertido |
| `A>x]` | flecha |

Las curvas se aproximan con algunos puntos intermedios (`curved=1`). Las aristas casi rectas van sin puntos, para que draw.io las trace directo.

`mdocs build drawio --json` reporta cómo se exportó cada diagrama (`native`, `image` o `code`). `mdocs check` y `mdocs context` lo anticipan sin abrir Chrome.

## Modo image

Hace lo mismo que antes de este cambio: cada diagrama queda como imagen PNG. Ahora la imagen es una celda `shape=image` que se puede redimensionar.
