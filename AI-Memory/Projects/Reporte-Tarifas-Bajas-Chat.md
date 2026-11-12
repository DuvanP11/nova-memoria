---
proyecto: Reporte de Tarifas Bajas (Google Chat)
actualizado: 2026-10-30
---
# Reporte de Tarifas Bajas (Google Chat)

## Qué es y dónde vive
Reporte diario, a las 10 a. m. de Bogotá, de las tarifas por debajo del tarifario de los clientes del KAM "Pibox" (`commercial_manager_id` 5d2e17aa43cf630053538a77). Se publica en el espacio de Google Chat "Reporte de Tarifas Bajas".

- Código en el portal de Monitoreo: `app/services/tarifas/reporte_chat.rb`, la tarea `rake tarifas:reporte_chat` y la página `public/tarifa_ajustada/` (PR #238 a #243).
- Solo las tarifas con servicios en los últimos 6 meses llevan tarjeta. Las de clientes sin uso están en un Google Sheet aparte, que es una foto del 30 de octubre.

## Cómo se corre / se prueba
- En producción, un CronJob corre la tarea cada hora y ella decide qué hacer según la hora: el reporte diario a las 10 a. m. y la verificación de ajustes entre las 7 a. m. y las 8 p. m.
- A mano: `rails tarifas:reporte_chat MODO=diario FORZAR=1`.
- No hay Ruby 3 local. Las pruebas son un harness en Ruby 2.6 que carga el service real con stubs.

## Estado actual
- El código está en producción. Falta que IT (Fernando) cargue el secreto `GOOGLE_CHAT_WEBHOOK_TARIFAS` y cree el CronJob horario.
- El 30 de octubre se hizo un envío manual: 616 tarifas bajas, 249 tarjetas.
- Al usuario le interesa sobre todo el diario. El ✅ de ajustadas y el informe mensual (día 30 y día 5) quedaron como extras.

## Trampas conocidas
- El KAM es la cuenta "Pibox" y se filtra por ID. NO existe un KAM con el nombre Duvan Perilla.
- `dperilla` en ClickHouse ya solo lee: no tiene CREATE ni INSERT. El estado lo escribe la app en `auditoria_resoluciones` con `ambito='chat_tarifas'`.
- La réplica de `fare_configs` llega con horas de atraso.
- Same Day/Next Day se lee de `fare_configs.express_service`. En `bookings` ese campo siempre viene en true.
