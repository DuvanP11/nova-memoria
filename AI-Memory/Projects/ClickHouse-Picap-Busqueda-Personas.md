---
proyecto: ClickHouse Picap — búsqueda de personas (correo/celular/documento)
actualizado: 2026-11-09
---
# Proyecto

## Qué es y dónde vive
Mapa verificado de tablas en `picapmongoprod` (ClickHouse, https://clickhouse.picap.io:8443, usuario `dperilla`) para buscar personas por correo, celular o documento. Motivo: en `passengers` las columnas canónicas `email`/`phone` están enmascaradas (valores tipo `Passenger@picap.co`, `9999999999`); los datos reales viven en variantes `txt_*` y en otras tablas.

## Cómo se corre / se prueba
Patrón curl estándar con password oculto (no hay clickhouse-client local):
```
read -s "CH_PASS?Contraseña: "; echo; curl -s -u "dperilla:$CH_PASS" "https://clickhouse.picap.io:8443" --data-binary "QUERY FORMAT TSVWithNames"; unset CH_PASS
```
Queries verificadas (reemplazar VALOR antes de ejecutar):
- Por correo: `SELECT txt_email, txt_phone FROM picapmongoprod.vw_dim_customers_pibox WHERE lowerUTF8(txt_email) = lowerUTF8('VALOR')`
- Por celular: `SELECT txt_phone, cod_identification, document_type FROM picapmongoprod.passengers_w_data WHERE txt_phone = 'VALOR'`
- Por documento: la anterior con `WHERE cod_identification = 'VALOR'`, más cruce `SELECT document_number, document_type, passenger_email FROM picapmongoprod.police_records_rechecks WHERE document_number = 'VALOR'`

## Estado actual
Verificado end-to-end (2026-11-09) con caso real: correo → celular. Ninguna tabla tiene los 3 datos visibles a la vez; el celular es el puente entre correo (vw_dim_customers_pibox / police_records_rechecks) y documento (passengers_w_data). Fuentes secundarias con datos reales: `customers` (email, phone), `payment_transactions` (email, phone, data_documento, data_email), `picap_chat_users` (email), `epayco_wallet_recharges` (x_customer_document/x_customer_email).

## Trampas conocidas
- El enmascaramiento aplica a columnas canónicas; las `txt_*` tienen datos reales.
- `vw_dim_customers_pibox.txt_phone` a veces trae indicativo de país (ej. 51 Perú); si la búsqueda exacta falla, probar `endsWith(txt_phone, '...')`.
- En `passengers_w_data`, `document_type` a veces viene vacío: no filtrar por esa columna.
- `tmpqrs_passengers` descartada: todo enmascarado y document_type basura.
- Reemplazar el placeholder del WHERE antes de correr; si no, la query devuelve solo encabezados (0 filas) sin error.

## Actualización 2026-11-09: contacto del CLIENTE (empresas)
Para reportes de empresas por KAM, la tabla `companies` YA tiene el contacto del cliente con datos reales (verificado, NO está enmascarada): `email`, `invoicing_email`, `phone`, `rut_document`, `legal_representative_document` (todas Nullable(String)). No hacen falta joins extra: agregar `c.email`, `c.invoicing_email`, `c.phone` directo al SELECT. Trampas: `rut_document` y `legal_representative_document` existen pero suelen venir vacías (respaldo para NIT: `payment_transactions.data_documento`); hay empresas sin email o sin phone; `phone` a veces con espacios o fijo (601...); al pegar TSV, columnas vacías colapsan y un email puede verse "concatenado" con el phone (artefacto visual, no de datos). Llaves descubiertas: `customers.company_id` → companies (1:N), `vw_dim_customers_pibox.id_company` → companies (plan B con GROUP BY + any() si companies se enmascara). El enmascaramiento de passengers aplica también si se une passengers por commercial_manager_id (KAM): para contacto del KAM usar passengers_w_data/police_records_rechecks como en la sección principal.
