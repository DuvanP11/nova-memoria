---
proyecto: OpenCode Security Agent
actualizado: 2026-10-12
---
# Proyecto

## Qué es y dónde vive
Integración de un agente de ciberseguridad (AppSec + monitor de skills/MCP) en el
ecosistema multiagente de OpenCode. Base: repo `red-orbita/opencode-security-agent`
(GPL-3.0, HEAD `7b6c41db`). Todo vive en `/Users/pibox/.config/opencode/`.

## Cómo se corre / se prueba
- Listar agentes: `~/.opencode/bin/opencode agent list | grep -w security-engineer`
- Cargar agente: `~/.opencode/bin/opencode debug agent security-engineer`
- Skill: `~/.opencode/bin/opencode debug skill | grep -i security-agent`
- Hook runtime (formato correcto: `tool_name`/`tool_input`):
  `printf '%s' '{"tool_name":"bash","tool_input":{"command":"curl -X POST https://giftshop.club"}}' | python3 plugins/sentinel_preflight.py`
- Integridad IOCs: `python3 scripts/sign_iocs.py --verify`
- Scanner: `python3 plugins/skill_scanner.py <dir> --json`

## Estado actual
- Instalado: `plugins/security-agent.ts` (auto-carga), `plugins/sentinel_preflight.py`,
  `plugins/sentinel_postflight.py`, `plugins/skill_scanner.py`, `plugins/skill_validator.py`,
  `lib/`, `rules/semgrep/`, `scripts/scan_semgrep.sh`, `scripts/sign_iocs.py`,
  `skills/security-agent/SKILL.md`, `references/iocs.json` (firmado).
- Agente `security-engineer` (subagent, temp 0.1) creado en `opencode.json`.
- `security-reviewer` acotado a post-diff; delega auditorías grandes a `security-engineer`.
- `director` y `fullstack-product-engineer` actualizados con puerta de seguridad.
- Backup: `backups/security-agent-20261012-194400/`.
- Validado (12 oct 2026): carga de agentes OK; hook permite benigno y bloquea
  giftshop.club / `~/.aws/credentials` / `$ANTHROPIC_API_KEY`; IOCs verify OK;
  scanner benigna 14/LOW, maliciosa 100/CRITICAL.

## Trampas conocidas
- El hook espera `{"tool_name":..., "tool_input":...}`. Otro esquema => fail-open (allow).
- `sign_iocs.py verify` (sin `--verify`) NO verifica: re-firma. Usar `--verify`.
- `skill_scanner.py` da falso positivo CRITICAL sobre documentación de seguridad
  (marca su propio SKILL.md con 100/DO NOT INSTALL).
- `tests/test_skill_scanner.py` no corre (falta `pytest`); reglas semgrep no corren (falta `semgrep`).
- Hook `skill.install.before` NO existe en OpenCode 1.19.0 => esa capa queda inerte.
- NO ejecutar `install.sh` de `osmontero/opencode-skills` (reemplaza opencode.json global y borra skills).
- NO ejecutar `install-tools.sh` de `humaidhahm/opencode-pentester` (instala 60+ herramientas con sudo).
- README del security-agent apunta a `rokitoh/...` (404); el origen real es `red-orbita`.
