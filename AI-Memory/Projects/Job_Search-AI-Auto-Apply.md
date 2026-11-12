---
proyecto: Job_Search / AI Auto Apply
actualizado: 2026-11-05
---
# Job_Search — módulo AI Auto Apply

## Qué es y dónde vive
Agente de empleo personal dentro del portal Flask `~/dev/Job_Search` (repo `DuvanP11/Job_Search`, rutas `/autoaplicar/*`).
Busca vacantes, las evalúa contra el perfil, genera CV/carta a la medida y completa formularios con Playwright; envía solo con autorización.
Doc completa en el repo: `docs/AI_AUTO_APPLY.md` (+ `docs/AUDITORIA.md`, `docs/INVESTIGACION_REFERENCIAS.md`).

## Cómo se corre / se prueba
- Web: `python app.py` → `/autoaplicar/panel`. Worker aparte: `python -m autoapply.worker` (`--una-vez`).
- Tests: `.venv/bin/python -m pytest` (196; incluye Chromium real contra ATS simulados en `tests/servidor_ats.py`). Python 3.14 local, el proyecto declara 3.11.
- Envío real SOLO con `AUTOAPPLY_ENABLE_SUBMIT=1` en el worker; sin eso hace dry-run con capturas.

## Estado actual (PR #12–#20 mergeados en main)
Hecho: auditoría, capa de IA (Ollama → OpenRouter → OpenAI/Anthropic, con fallback), matching por requisito con excluyentes, importar CV,
conectores Greenhouse/Lever/Ashby/SmartRecruiters (APIs públicas) + ElEmpleo/Computrabajo, documentos PDF/DOCX validados anti-invento,
cola persistente + autorización + modo autónomo (apagado por defecto), motor Playwright (Greenhouse, Lever), UI de 12 secciones, CSRF.
Pendiente: dónde correr el worker (Mac vs Railway: sin decidir), activar CI (`docs/ci-tests.yml.ejemplo`), CSRF del login/registro original,
nunca se hizo una postulación real: la primera debe ser en modo asistido mirando el dry-run.

## Trampas conocidas
- `gh pr merge` falla con "Something went wrong" (GraphQL): usar `gh api -X PUT repos/DuvanP11/Job_Search/pulls/N/merge -f merge_method=merge`.
- SSH a GitHub dejó de autenticar en la sesión: push/pull por HTTPS con `git -c credential.helper='!gh auth git-credential' ...`.
- El token de `gh` no tiene scope `workflow`: no se pueden subir archivos de `.github/workflows` sin `gh auth refresh -s workflow`.
- Un formulario REAL de Greenhouse (solo lectura) destapó bugs que los fixtures no: pregunta legal con "location" se clasificaba como ciudad; selectores react-select (`role=combobox`) con input sombra.
- `Store.mutate` escribe su copia previa: no guardar en la MISMA colección dentro de la función de mutate.
- La IA real (qwen3:14b) puso `[Nombre del destinatario]` en la carta: `validar_texto_generado` rechaza marcadores sin rellenar.
