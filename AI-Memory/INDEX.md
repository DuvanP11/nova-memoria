# AI-Memory: índice

Memoria compartida entre OpenCode, Claude Code y ECC. Son archivos Markdown normales: léelos y escríbelos con las herramientas de archivos, no hace falta ningún plugin.

- [[Preferences]]: preferencias técnicas y forma de trabajar del usuario.
- `Projects/`: una nota por proyecto (estado, rutas, comandos, trampas).
- `Decisions/`: decisiones técnicas y su motivo.
- `Errors/`: errores ya resueltos y la solución verificada.
- `Tasks/`: pendientes y próximos pasos.

Relacionado (otra memoria, no se mezcla): `Nova/` es la memoria del asistente Nova.

## Proyectos
- [[Projects/OpenCode-Security-Agent]]: agente AppSec + monitor de skills/MCP en OpenCode (estado, pruebas, trampas).
- [[Projects/Agentes-OC]]: sitio web visual del ecosistema OpenCode (agentes, skills, seguridad, guion de llamada, recursos Win/Mac).
- [[Projects/Oficina-Pixel-OpenCode]]: oficina pixel (Agent-Office + plugin propio pixel-office.ts) que muestra en vivo las sesiones y subagentes de OpenCode.
- [[Projects/NovaCode-Paridad-OpenCode]]: CLI de agente local (nova/novacode) y auditoría de paridad contra OpenCode 2.2.5 (docs/, brechas P0).
- [[Projects/Job_Search-AI-Auto-Apply]]: agente de empleo en `~/dev/Job_Search` (`/autoaplicar`): matching, documentos, cola, Playwright; envío real solo con `AUTOAPPLY_ENABLE_SUBMIT=1`; trampas de gh/GitHub.
- [[Projects/ClickHouse-Picap-Busqueda-Personas]]: mapa verificado de tablas en picapmongoprod para buscar personas por correo/celular/documento (passengers está enmascarado) y contacto de clientes directo en `companies`.

## Errores resueltos
- [[Errors/2026-10-29-evasion-comisiones-mx-ni-vacios]]: el reporte de evasión de comisiones "no mostraba" MX/NI (monedas mezcladas + estado OK falso); versión corregida v2 verificada.

## Decisiones recientes
- [[Decisions/2026-10-12-security-agent-integracion]]: crear `security-engineer`, instalar runtime antimalware y puerta de seguridad en director/fullstack.
- [[Projects/Reporte-Tarifas-Bajas-Chat]]: reporte diario de tarifas bajas del KAM Pibox a Google Chat desde el portal de Monitoreo (falta secreto + CronJob de IT).
- [[Decisions/2026-11-02-ahorro-tokens-opencode]]: 11 skills fuera de `instructions` (~30k tokens por petición), DCP 3.2.0 instalado; el barrido de memoria DREAM es el gran gasto oculto.
