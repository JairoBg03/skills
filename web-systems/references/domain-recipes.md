# Recetas de dominio por tipo de sistema

Entidades núcleo, máquina de estados central y los errores que cuestan caro.
Los nombres de estados son referencia — se ajustan al negocio real del discovery.

## Reglas transversales (aplican a TODOS)

- **Dinero en centavos** (`integer`), moneda explícita (`currency char(3)`). El total lo calcula el servidor desde la DB, nunca del payload del cliente.
- **Snapshot en el momento de la transacción**: `order_items.unit_price_cents`, `trips.fare_cents` se congelan al crear. El catálogo/tarifario cambia; el histórico no.
- **Estados con máquina explícita** en `domain/` (ver module-blueprint). El UPDATE valida transición dentro de la MISMA transacción.
- **Webhooks**: verificar firma + tabla `webhook_events` con UNIQUE sobre el id externo → reintentos idempotentes gratis.
- **Timestamps en UTC** (`timestamptz`), la zona horaria es un problema de presentación — salvo reservas (ver abajo).

## Delivery (Rappi-like)

- **Entidades**: store, product, cart, order, order_item, courier, delivery, payment
- **Estados del pedido**: `pending → confirmed → preparing → ready → picked_up → delivered`, con `cancelled` alcanzable solo desde `pending/confirmed`. Quién dispara cada transición sale del discovery (comercio confirma, repartidor recoge…).
- **Tracking**: el courier publica posición cada 5–10s por `RealtimePort` (canal por pedido). NO guardar cada ping en la DB — solo hitos (asignado, recogido, entregado) y última posición conocida.
- **Comisiones**: calcular y GUARDAR en el pedido (`platform_fee_cents`, `store_amount_cents`, `courier_amount_cents`). Si la fórmula vive solo en código, cambiarla rompe la contabilidad histórica.
- **Efectivo contra entrega**: es un estado de pago más (`cod_pending → cod_collected`), no un hack.

## Ride-hailing (Uber-like)

- **Entidades**: rider, driver, vehicle, trip, fare, rating
- **Estados del viaje**: `requested → matched → arriving → in_progress → completed`, `cancelled_by_rider` / `cancelled_by_driver` con reglas de penalidad distintas.
- **Matching**: conductores disponibles cerca con PostGIS:

```sql
SELECT driver_id FROM driver_locations
WHERE available = true
  AND ST_DWithin(location, ST_MakePoint($lng, $lat)::geography, 3000)  -- 3 km
ORDER BY location <-> ST_MakePoint($lng, $lat)::geography
LIMIT 5;
```

- **Asignación sin carrera de dos viajes al mismo conductor**: `UPDATE drivers SET current_trip_id = $1 WHERE id = $2 AND current_trip_id IS NULL` — si afecta 0 filas, el conductor ya fue tomado; probar con el siguiente.
- **Tarifa**: snapshot al finalizar (`base + distancia + tiempo`), desglose guardado en `fare`.

## Catálogo / streaming (Netflix-like)

- **Entidades**: account, profile (varios por cuenta), title, category, subscription, watch_progress
- **Catálogo**: columnas fijas para lo que se filtra/ordena; `metadata jsonb` para lo variable (elenco, etiquetas). No inventar 40 columnas.
- **Búsqueda**: full-text nativo de Postgres antes de pensar en nada más:

```sql
ALTER TABLE titles ADD COLUMN search tsvector
  GENERATED ALWAYS AS (to_tsvector('spanish', title || ' ' || coalesce(description, ''))) STORED;
CREATE INDEX titles_search_idx ON titles USING gin(search);
```

- **Suscripciones**: el estado (`active / past_due / cancelled`) lo dictan los WEBHOOKS de la pasarela, no el flujo de checkout. El acceso se chequea contra ese estado en cada request de contenido.
- **Video/media**: NUNCA hostear ni transcodificar propio en la base — Mux, Cloudflare Stream o Bunny. El sistema guarda referencias y firma URLs.
- **Continuar viendo**: `watch_progress (profile_id, title_id, seconds, updated_at)` con upsert. Simple y suficiente.

## Reservas (Airbnb / citas / canchas)

- **Entidades**: resource, availability_rule, booking, payment
- **Estados**: `pending → confirmed → completed`, `cancelled` con política (ventana de reembolso guardada en la reserva).
- **La regla de oro — doble reserva imposible A NIVEL DE DB**, no solo en código:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE bookings ADD COLUMN period tstzrange NOT NULL;
ALTER TABLE bookings ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (resource_id WITH =, period WITH &&)
  WHERE (status <> 'cancelled');
```

Dos requests simultáneos al mismo cupo: uno inserta, el otro recibe error de constraint y se maneja. Sin esto, la doble reserva es cuestión de tráfico.
- **Zonas horarias**: almacenar UTC + `timezone` DEL RECURSO. "Las 10am" son las 10am de la cancha, no del navegador del cliente.

## Marketplace multi-vendor

- **Entidades**: vendor, product, order (con items de VARIOS vendors), payout, review, ledger_entry
- **Saldos como ledger append-only**: cada movimiento es una fila inmutable (venta +, comisión −, payout −). El saldo es `SUM(amount_cents)`. Una columna `balance` que se actualiza termina descuadrada y sin historia para auditar.
- **Split de pagos**: el pedido cobra al cliente una vez; el reparto a vendors es asiento en el ledger + payout programado (job), no N cobros.
- **Reviews**: solo con compra verificada (`review.order_item_id` NOT NULL + UNIQUE). Sin esto, el sistema de reputación nace muerto.
