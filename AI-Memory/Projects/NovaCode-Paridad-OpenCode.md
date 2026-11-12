---
proyecto: NovaCode (paridad con OpenCode)
actualizado: 2026-10-31
---
# NovaCode — paridad funcional con OpenCode

## Qué es y dónde vive
CLI de agente de programación local sobre Ollama dentro de
`/Users/pibox/Downloads/Asistente-de-IA-local-gratuita-main`. Paquete del agente:
`nova/novacode/` (9 archivos, 2463 líneas). Lanzador: `~/.local/bin/novacode`.

## Cómo se corre / se prueba
```bash
cd /Users/pibox/Downloads/Asistente-de-IA-local-gratuita-main
.venv/bin/python -m pytest tests/test_novacode.py -q   # 58 pruebas, <1 s
.venv/bin/python -m pytest tests -q                    # 416 pruebas, ~73 s
~/.local/bin/novacode --help
```

## Estado actual
Auditoría de paridad completada el 2026-10-31. Documentos en `docs/`:
`OPENCODE_PARITY.md` (matriz de 25 capacidades), `ARCHITECTURE.md`,
`IMPLEMENTATION_PLAN.md` (fases 0–3), `PERFORMANCE_BASELINE.md`, más
`PROJECT_STATUS.md` y `AGENTS.md` en la raíz. Código del motor **sin modificar**.

Brechas P0 identificadas: permisos declarativos, `AGENTS.md` completo (hoy solo
700 caracteres del primer archivo), compactación con resumen (hoy poda
destructiva) y configuración sin editar Python.

## Trampas conocidas
- No revertir cambios locales sin permiso: `render.py` modificado (banner con
  mascota) y `mascota.py`, `phone_bridge.py`, `start_phone_bridge.sh`,
  `memory/*.bak.json` sin seguimiento.
- macOS sin `timeout` (usar `gtimeout`).
- El guardián del entorno bloquea tuberías de descarga directa a intérpretes,
  IPs crudas (`127.0.0.1`) y `history` con redirección.
- OpenCode de referencia: `anomalyco/opencode` (rama `dev`, 2.2.5, MIT);
  `sst/opencode` redirige. No copiar su arquitectura Effect.

## Avance 2026-11-02 (fase 1.2 cerrada tras 3 rondas)
Motor de permisos implementado y endurecido: `permissions.py`, `agent.py`,
`tools.py`, `config.py`, `commands.py`, `session.py`, `cli.py`.
Semántica: última regla gana dentro de capa; el proyecto solo restringe.
- `leer` es paraguas de lectura y filtra `buscar`, `buscar_codigo`, `arbol`,
  `listar`, `git diff` y el resumen del proyecto (README/AGENTS).
- Resolución de rutas + `_legible` + revalidación pre-ejecución (compara
  efecto, no solo denegar).
- `permitir` mutante del proyecto se degrada a `preguntar` salvo
  `confiar_en_proyectos` en la config **global**; el techo global aplica el
  efecto más restrictivo en tiempo de decisión.
- `/permitir` guarda autorizaciones en la config global y restricciones en el
  proyecto. Config global symlink se ignora (opt-in `NOVACODE_CONFIG_ENLACE=1`).
- `git` saneado (`diff.external`, textconv, fsmonitor, pathspec literal).
- Sesiones: id y raíz validadas; `/resume` no mezcla proyectos.
Evidencia: `535 passed` (suite completa, 68.8 s), `177` del núcleo.
Pendiente: fase 1.3 (AGENTS.md completo) y 1.4 (compactación con resumen).

## Avance 2026-11-02 (fase 1.3 cerrada y verificada)
La carga de instrucciones quedó implementada en `nova/novacode/instructions.py`
y conectada al prompt real desde `agent.py`: descubre `AGENTS.md`/`CLAUDE.md`
globales, de raíz y subdirectorios hasta profundidad 2; deduplica rutas; carga
hasta 20 000 caracteres por archivo y 24 000 en total; avisa si recorta;
rechaza URLs remotas; respeta el filtro de permisos y recarga entre turnos.
Se añadieron `tests/test_novacode_instructions.py` con 5 pruebas de aceptación.

Evidencia ejecutada:
- `.venv/bin/python -m pytest tests/test_novacode_instructions.py tests/test_novacode.py -q` → `63 passed in 0.54s`.
- `.venv/bin/python -m pytest tests -q` → `540 passed, 13 warnings in 68.65s`.
- `git diff --check` → sin salida/errores.

La matriz `docs/OPENCODE_PARITY.md` y `PROJECT_STATUS.md` fueron actualizados.
Pendiente inmediato: fase 1.4, compactación con resumen estructurado.

## Avance 2026-11-02 (fase 1 completa)
La fase 1.4 también quedó implementada: compactación al superar el 85% del
presupuesto, resumen con plantilla estructurada, reintento y fallback extractivo,
conservación literal del requisito inicial y de la cola, persistencia de resumen
y corte sin borrar turnos originales, y comando `/compactar`.

Evidencia independiente:
- `.venv/bin/python -m pytest tests/test_novacode_compactacion.py tests/test_novacode.py -q` → `64 passed in 0.48s`.
- `.venv/bin/python -m pytest tests -q` → `546 passed, 13 warnings in 68.33s`.
- `git diff --check` → sin errores.

Queda recomendado ejecutar la fase 0 de mediciones reales (latencia, tokens,
parser y arranque). Luego seguiría la fase 2: continuación tras límite,
reintentos por turno, `patch`, revert y más acciones Git. La fase 3 (skills,
subagentes, MCP, LSP, adjuntos y web) es opcional y depende de uso real.

## Avance 2026-11-02 (fases 0–3 prácticas completadas)
Se completaron las tareas razonables de fases 0–3 sin tocar `protocol.py` ni
agregar dependencias: continuación con tope configurable, reintentos
clasificados, `patch` atómico multi-hunk, `/revertir`, `git log/show/blame`
limitados, skills locales explícitas y subagentes declarativos que comparten
sesión/permisos. La revisión de seguridad corrigió traversal/symlinks en skills,
el filtrado de `git blame`, reintentos agotados, cambios de proyecto atómicos,
validación estricta de patches y carga segura de sesiones.

La medición real de Ollama quedó registrada en `docs/PERFORMANCE_BASELINE.md`:
`qwen2.5-coder:7b` mediana 6028.354 ms, peor 8827.068 ms, 99 tokens de prompt
y 121 de evaluación; `qwen3:14b` mediana 41845.903 ms, peor 44832.600 ms, 80
tokens de prompt y 405 de evaluación. Parser generado: qwen2.5-coder 20/20,
qwen3 20/20, llama3.1 0/20; `nomic-embed-text` no aplica por no ser generativo.
Arranque `--help` medido por separado: mediana 49.701 ms y peor 57.279 ms en
la última corrida. El script reproducible es `scripts/medir_fase0.py`.

Evidencia final independiente:
- `.venv/bin/python -m pytest tests -q` → `565 passed, 13 warnings, 79.19 s`.
- `.venv/bin/python -m pytest tests/test_medir_fase0.py tests/test_novacode_code_review.py tests/test_novacode_fase2.py -q` → `19 passed`.
- `.venv/bin/python scripts/medir_fase0.py --skip-expensive` → Ollama HTTP 200, 4 modelos detectados, parser sintético 20/20.
- `git diff --check` → sin errores.

Pendiente por decisión de alcance: MCP, LSP, adjuntos, websearch/webfetch y
aislamiento real de subagentes; no se implementan sin un caso de uso concreto.
