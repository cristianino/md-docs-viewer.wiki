# draw.io Export

Built with `mdocs build drawio [--mode auto|image]` or from `/drawio?mode=...`. The result is a `.drawio` file with **one page per Mermaid diagram**, named `{document title} #{n}`.

## Auto mode (default)

Mermaid renders each diagram in Chrome. The actual position and size of every element is read from the resulting SVG and turned into native draw.io cells with the same layout.

| Mermaid type | Result | Details |
|---|---|---|
| `flowchart` / `graph` | **Native** | Shaped nodes, edges attached to their nodes (moving a node moves the arrow), labels, subgraphs, dotted and thick edges, `classDef`/`style` colors |
| `sequenceDiagram` | **Native** | Participants, lifelines, solid and dashed messages with arrows, self-messages, notes, activations, `loop`/`alt` blocks |
| `stateDiagram` / `stateDiagram-v2` | **Native** | States, start and end, labeled transitions |
| `classDiagram` | **Native** | Class with a bold name, a separator and its members; labeled relations |
| `pie`, `gantt`, `erDiagram`, `journey`, `mindmap`, `timeline`, `gitGraph`, … | **Image** | Embedded PNG, with a note on the page naming the type |
| Diagram with a syntax error | **Code** | The Mermaid source in a text box |

Flowchart shape mapping:

| Mermaid | draw.io |
|---|---|
| `A[x]` | rectangle |
| `A(x)` | rounded rectangle |
| `A([x])` | stadium (`arcSize=50`) |
| `A[[x]]` | `process` |
| `A[(x)]` | `cylinder3` |
| `A((x))` / `A(((x)))` | ellipse / double ellipse |
| `A{x}` | rhombus |
| `A{{x}}` | hexagon |
| `A[/x/]` / `A[\x\]` | parallelogram |
| `A[/x\]` / `A[\x/]` | trapezoid / inverted trapezoid |
| `A>x]` | arrow |

Curved edges are approximated with a few waypoints (`curved=1`). Nearly straight edges get none, so draw.io draws them directly.

`mdocs build drawio --json` reports how each diagram was exported (`native`, `image` or `code`). `mdocs check` and `mdocs context` predict it without opening Chrome.

## Image mode

Every diagram becomes a PNG image, as in the original version of mdocs. The image is a resizable `shape=image` cell.
