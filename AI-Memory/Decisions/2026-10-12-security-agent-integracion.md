---
fecha: 2026-10-12
proyecto: OpenCode Security Agent
---
# Decisión: integrar security-engineer en vez de duplicar security-reviewer

**Qué se decidió:**
- Crear un agente NUEVO `security-engineer` (AppSec integral: código, dependencias,
  secretos, authn/authz, cadena de suministro de skills/plugins/MCP, CI/CD, informes)
  con permisos mínimos (subagent, temp 0.1). Acotar `security-reviewer` a revisión
  post-diff y que delegue auditorías grandes en `security-engineer`.
- Instalar el runtime de `red-orbita/opencode-security-agent` (plugin + hook Python +
  IOCs + scanner) a nivel usuario.
- Conectar una puerta de seguridad en `director` y en `fullstack-product-engineer`.

**Por qué:**
- Ya existían `security-reviewer`, `quality-auditor` y `code-reviewer`: crear otro
  "revisor" habría duplicado funciones. Se separó por alcance (focalizado vs integral).
- El runtime del repo aporta protección en tiempo de ejecución (tool.execute.before)
  con cero costo de LLM, cubriendo lo que un agente estático no ve.

**Alternativas descartadas:**
- Instalar `humaidhahm/opencode-pentester`: su `install-tools.sh` instala 60+ herramientas
  con sudo/apt/brew/pip `--break-system-packages`. Demasiado invasivo sin revisión previa.
- Ejecutar el `install.sh` de `osmontero/opencode-skills`: es DESTRUCTIVO (reemplaza
  `opencode.json` global y borra skills no incluidas en su repo).
- Usar el hook `skill.install.before`: no soportado en OpenCode 1.19.0.
