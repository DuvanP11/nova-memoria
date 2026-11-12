# Ahorro de tokens en OpenCode (2026-11-02)

**Decisión**
- `opencode.json → instructions` ya no carga 11 SKILL.md (~124 KB ≈ 30k tokens) en cada petición de cada agente; quedan AGENTS.md + instructions/INSTRUCTIONS.md. Las skills siguen disponibles bajo demanda (herramienta skill).
- Plugin DCP `@tarquinen/opencode-dcp@3.2.0` (versión fija, revisado: sin scripts de instalación; red solo para consultar versión en npm). Comando `/dcp` para ver ahorro.
- Respaldo: `~/.config/opencode/backups/ahorro-tokens-20261102-161225/opencode.json`.

**Motivo**
- Las tareas DREAM de `@cioffi_ai/opencode-memory` (sesiones "memory-consolidation") no fijan modelo ni agente: usan el agente por defecto (director) con todas las instrucciones. El barrido repasa 8 sesiones nunca consolidadas cada 10 min.

**Pendiente (lo hace el usuario; el clasificador bloqueó editar ~/.zshrc)**
- `OPENCODE_MEMORY_SWEEP_MS=21600000`, `OPENCODE_MEMORY_SWEEP_BATCH=2`, `OPENCODE_MEMORY_TRANSCRIPT_CHARS=8000`.
- Tras pagar un plan: modelo barato para subagentes.

**Actualización 2026-11-02:** el usuario añadió las 3 variables a ~/.zshrc; verificado que una shell nueva las carga.

**Modelos con OpenCode Go (2026-11-02):** model=opencode-go/kimi-k3 (director y primarios), small_model=glm-5.3-flash, 18 subagentes de código=kimi-k2.7-code, 29 resto=glm-5.3-flash. Probado con opencode run. Respaldo backups/modelos-go-20261102-162402.
