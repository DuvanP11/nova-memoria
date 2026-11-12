---
fecha: 2026-10-29
proyecto: ClickHouse Picap / reporte de evasión de comisiones
---
# Error: el reporte de evasión de comisiones "no mostraba datos" de México y Nicaragua

**Causa verificada** (con consultas directas a ClickHouse, ventana 25–29 oct 2026):
- Los datos SÍ existen: MX 133 y NI 2.159 filas devueltas por la query. El problema era de lectura, no de extracción.
- Suma de monedas distintas (COP + MXN + NIO) presentada toda con "$" → MX aparecía como "$3" y parecía vacío.
- `obtener_tasa_comision()` devolvía 0.10 en sus 4 ramas: el if/elif por país era código muerto.
- Las filas de MX/NI quedan al final de la hoja `Resumen` (orden de aparición, CO primero con ~62k filas) → parecía que no estaban.
- El universo evaluable es chico de verdad: de 137 cancelaciones MX solo 23 tienen el patrón evento 20 → 26 (conductor aceptó y luego canceló). El resto son status 102 (canceló el pasajero) sin evento 26.

**Solución que funcionó:**
- Nueva versión: `/Users/pibox/Downloads/Automatizacion_evasion_de_comisiones_v2.py` (el original no se tocó).
- Moneda y TRM por país (tabla `trms`), columnas en moneda local + `*_usd`.
- Estado explícito `SIN_DATOS` en vez de "OK" cuando falta el evento 26 (antes el error se enmascaraba).
- Regex de coordenadas acotado por `substring(events, position(...))` y acepta enteros.
- Hoja `Diagnostico` con el embudo por país.
- Parámetros `--desde --hasta --paises --comision`; credenciales por variables de entorno `CH_*`.

**Cómo reconocerlo la próxima vez:**
- Si un país "sale en cero", primero mirar el embudo: bookings → cancelados 100/102 → con evento 20 → con evento 26 → con GPS. El cuello suele estar en el evento 26.
- Nunca sumar montos de países con moneda distinta sin normalizar a USD.
- Trampas de ClickHouse encontradas: `toTimeZone()` exige zona horaria constante (usar `multiIf` con varias llamadas), y clickhouse_connect exige `{param:String}` en los placeholders.
- La regla actual NO detecta el patrón "conductor convence al pasajero de cancelar" (status 102): pendiente definir esa regla con negocio.

## Anexo: la penalización del 5% "no aparecía" en MXN/NIO
**Causa verificada (2 bugs distintos, 2026-10-29):**
1. El original v1 hacía `(comision_evadida * 0.05).round(0)`. En COP la comisión es de miles y el redondeo no molesta, pero en MXN/NIO la comisión por servicio es de 2–8 unidades → el 5% (0,10–0,40) quedaba en **CERO**. Por eso "casi todo en cero".
2. En la v2 yo pasaba `None` como columna USD de la penalización en el `Resumen`, así que la celda `Valor_USD` salía vacía.

**Solución que funcionó:**
- Quitar todo `.round()` por fila; redondear solo al presentar, con 4 decimales cuando |valor| < 1 (`fmt()`).
- Añadir columna `recargo_usd`.
- Nuevos flags: `--penalidad` (default 0.05) y `--base-penalidad {comision,servicio}`. El default es `comision` porque es lo que hacía el original; **no se cambió el criterio de negocio en silencio**. Con base `servicio` la penalización es 10x mayor.

**Cómo reconocerlo la próxima vez:**
- Montos que "salen en cero" en monedas de denominación baja suelen ser un `round(0)` heredado de un contexto COP.
- Antes de dar por bueno un reporte multi-moneda, revisar que **ninguna celda de valor quede vacía**: una celda vacía y un cero se ven igual para el usuario.

## REGLA DE NEGOCIO CONFIRMADA (2026-10-29, por el usuario)
Solo aplica a **evasión confirmada**. Ambas tasas van sobre el **valor estimado del servicio** (`costo_estimado`), no sobre la comisión:
- Comisión evadida = **10%** del valor estimado.
- Penalidad = **5%** del valor estimado (extra, misma base).
- Total a cobrar = **15%** del valor estimado.

Implicación: el script original calculaba la penalización sobre la comisión (5% de 10% = 0,5% del servicio), **10 veces menos** de lo que corresponde. Ya quedó corregido con `--base-penalidad servicio` como default.

Validación aritmética ejecutada sobre el reporte (25–29 oct 2026): CO 10,0000% / 5,0000% / 15,0000%; MX y NI idénticos. Cierra exacto.

## Anexo: usabilidad — el rango de fechas debe verse en el archivo
El usuario pidió que el filtro de fechas NO dependa de argumentos de consola, porque quien abre el script debe ubicarlo de un vistazo (en el original v1 las fechas estaban visibles en la query, líneas 84-85).
**Solución:** bloque `CONFIGURACIÓN RÁPIDA` al inicio del archivo con `FECHA_DESDE`, `FECHA_HASTA`, `PAISES`, `COMISION`, `PENALIDAD` como constantes; los flags de CLI siguen existiendo y tienen prioridad. Dentro de los dos QUERY se dejó el comentario `-- ⬇⬇ RANGO DE FECHAS` marcando dónde se aplica.
**Regla para futuros scripts:** dejar los parámetros que el usuario toca seguido como constantes visibles arriba del archivo, y los avanzados como flags. No esconder lo cotidiano detrás de argparse.
