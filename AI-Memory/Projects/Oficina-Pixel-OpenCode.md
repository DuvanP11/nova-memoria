---
proyecto: Oficina pixel de OpenCode
actualizado: 2026-10-30
---
# Oficina pixel de OpenCode

## Qué es y dónde vive
Cada sesión de OpenCode (y cada subagente) aparece como un personaje en una oficina pixel art en vivo.
- Backend + oficina: `~/dev/agent-office` (clon sin modificar de shreyashp47/Agent-Office, commit 61fddba).
- Adaptador propio: `~/.config/opencode/plugins/pixel-office.ts` (un personaje por sesión; el `office-sync.ts` original NO se instaló porque mete un solo personaje por proceso).
- Lanzador, escena con 6 puestos y doc: `~/dev/pixel-office-opencode/` (README.md).
- Se descartó inkbottle/open-pixel-agents: es extensión de VS Code que solo ve las sesiones que ella misma crea con su propio `opencode serve`.

## Cómo se corre / se prueba
`~/dev/pixel-office-opencode/oficina` (abre http://127.0.0.1:4099/?demo=0), `oficina status`, `oficina stop`.
Depurar: `PIXEL_OFFICE_DEBUG=/ruta/log opencode ...`. Apagar sin borrar: `PIXEL_OFFICE_OFF=1`.

## Estado actual
Probado 2026-10-30 con sesiones reales (`opencode run` 1.19.0): sesiones simultáneas, read/bash/task, subagentes, error controlado,
oficina cerrada (OpenCode sigue normal) y reconexión. El TUI que ya estaba abierto y OpenCode.app cargan el plugin al reiniciarse.

## Trampas conocidas
- La cuota gratis de OpenCode Zen (big-pickle y todos los `opencode/*-free`) estaba AGOTADA el 2026-10-30: "Free usage exceeded".
- Para probar con Ollama: `OPENCODE_CONFIG_CONTENT` con proveedor + agente mínimo; con los agentes reales el prompt pesa ~42k tokens y Ollama lo corta a 2k (num_ctx 4096), el modelo no ve herramientas.
- `opencode run` sin `</dev/null` se cuelga esperando stdin.
- El plugin de memoria cioffi crea subsesiones `memory-consolidation`/`rerank` cada ~2 min: aparecen como `↳ memory-consolid…` (es real).

## 2026-10-30 — puestos fijos
- Escena propia con 8 escritorios (2 filas de 4); `runtime/frontend/dist/src` ya no es enlace sino copia con `pickSpot` por puesto libre (escritorio fijo por agente). El clon sigue intacto.
- El adaptador saca a los subagentes bloqueados (reintento/error) a los 8 s y acorta los globos ("sin cuota · reintento N"). Causa: con la cuota agotada los hijos de la memoria se apilaban en la puerta (16/16 cupos).
- 2026-10-30: nombres humanos por tipo de agente en `runtime/frontend/dist/assets/nombres.json` (director = Jarvis; los eligió el usuario). Animación calmada (2 fps). Simulación de ambiente SOLO para agentes en reposo, pedida por el usuario; globos grises, el trabajo real la corta.
- 2026-10-30: salas (juegos, cocina, descanso; escena 960×880 con paso por puertas) y EQUIPO RESIDENTE de 27 agentes siempre visibles (pedido del usuario). Etiqueta verde = sesión real; el residente se convierte en la sesión real.
- 2026-10-30: integrada en el repo público Agentes-OC (PR #1, carpeta `oficina/`, sección web #oficina, prompts Claude Code/OpenCode). Instalador probado en macOS en carpeta aislada; Windows sin probar. De paso se arregló `js/data.js` (roto desde el 15-oct).

**2026-11-02:** ficha del agente al hacer clic (pensamientos 💭 / respuestas 💬 + historial). PR #4 en Agentes-OC. Requiere reiniciar OpenCode para que el plugin mande pensamientos.
