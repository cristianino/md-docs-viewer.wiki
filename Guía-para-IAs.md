# Guía para IAs

mdocs está pensado para que un agente (Claude Code, Codex, Cursor, scripts) pueda operar un proyecto sin adivinar.

## Flujo recomendado para un agente

```bash
mdocs context --json          # 1. entender: docs, títulos/anclas reales, diagramas, problemas
# 2. editar docs/*.md
mdocs new "Nuevo" --position 2 --json   # 3. crear página (o mdocs index si escribiste el .md a mano)
mdocs delete <id> --yes --json         #    borrar página: revisa brokenLinks en la respuesta
mdocs check --json            # 4. validar (exit 1 = errores)
mdocs build all --json        # 5. generar entregables y leer qué salió nativo o imagen
mdocs export -o site --json   # 6. (opcional) sitio estático para publicar
```

Propiedades útiles para automatizar:
- **Sin preguntas:** `mdocs init --yes ...` no pide nada por stdin.
- **JSON limpio:** con `--json`, stdout tiene solo JSON y el progreso va a stderr.
- **Sin estado:** `build` arranca y detiene su propio servidor, y `-C` permite trabajar en otra carpeta sin `cd`.
- **Códigos de salida estables:** ver [[Comandos]].

## AGENTS.md

`mdocs init` (o `mdocs agents`) crea `AGENTS.md`, el archivo que leen automáticamente varias herramientas de IA. Contiene:
- qué archivo hace qué
- los comandos de arriba
- las reglas de escritura: un `#` igual al `title`, `##` entra al índice, enlaces relativos entre `.md`, anclas al estilo GitHub, qué diagramas salen nativos

Para verlo sin escribirlo: `mdocs agents --print`.

## Ejemplo de salida de `mdocs check --json`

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
