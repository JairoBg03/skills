# Data layer — agregación en la DB y contrato de datos

El navegador dibuja; la base de datos calcula. Si un widget recibe más de ~2,000 filas, el diseño del data layer está mal.

## Contrato de datos normalizado

Todo widget consume la MISMA forma, venga de Postgres, MySQL o un servicio externo. Esto es lo que hace al dashboard portable entre stacks:

```ts
type WidgetData = {
  columns: { key: string; type: "time" | "category" | "number"; label?: string }[];
  rows: Record<string, string | number | null>[];
};
```

ECharts lo consume directo con su `dataset.source`. El backend adapta; el frontend nunca transforma datos de negocio.

## Filtros globales — un solo contrato para todos los widgets

```ts
type DashboardFilters = {
  from: string;                       // ISO — inclusive
  to: string;                         // ISO — exclusivo
  granularity: "hour" | "day" | "week" | "month";
  segments: Record<string, string>;   // { storeId: "…", status: "delivered" } — cross-filters activos
};
```

Validado con Zod (o el validador del stack) en el servidor. Cada endpoint de widget acepta EXACTAMENTE este contrato — así el cross-filtering es gratis.

## Recetas SQL (Postgres)

### Serie temporal con bucket dinámico

```sql
SELECT date_trunc($granularity, created_at AT TIME ZONE $tz) AS bucket,
       count(*)                        AS orders,
       sum(total_cents) / 100.0        AS revenue
FROM orders
WHERE created_at >= $from AND created_at < $to
  AND status <> 'cancelled'
GROUP BY 1
ORDER BY 1;
```

La comparación "vs período anterior" es la MISMA query con el rango desplazado — dos llamadas, el frontend superpone.

### Embudo desde los estados de la entidad

```sql
-- cuántos pedidos ALCANZARON cada etapa (no dónde están ahora)
SELECT count(*) FILTER (WHERE status_reached >= 1) AS confirmed,
       count(*) FILTER (WHERE status_reached >= 2) AS prepared,
       count(*) FILTER (WHERE status_reached >= 3) AS delivered
FROM orders_with_stage;  -- vista que mapea status → número de etapa
```

Un embudo con la foto actual (`GROUP BY status`) responde otra pregunta — decidir cuál pide el negocio.

### Top-N + "Otros"

```sql
WITH ranked AS (
  SELECT p.name,
         sum(oi.quantity * oi.unit_price_cents) AS revenue_cents,
         row_number() OVER (ORDER BY sum(oi.quantity * oi.unit_price_cents) DESC) AS rn
  FROM order_items oi JOIN products p ON p.id = oi.product_id
  JOIN orders o ON o.id = oi.order_id
  WHERE o.created_at >= $from AND o.created_at < $to
  GROUP BY p.name
)
SELECT CASE WHEN rn <= 10 THEN name ELSE 'Otros' END AS name,
       sum(revenue_cents) / 100.0 AS revenue
FROM ranked
GROUP BY 1
ORDER BY 2 DESC;
```

### Heatmap día × hora

```sql
SELECT extract(isodow FROM created_at AT TIME ZONE $tz) AS dow,
       extract(hour   FROM created_at AT TIME ZONE $tz) AS hour,
       count(*) AS orders
FROM orders
WHERE created_at >= $from AND created_at < $to
GROUP BY 1, 2;
```

## Adaptación al stack anfitrión

El patrón es idéntico en todos: `filtros validados → SQL agregado → WidgetData`.

| Stack | Dónde vive |
|-------|-----------|
| Next.js (sistema de la skill `web-systems`) | Server action o route handler por widget: `authz → Zod → query → WidgetData` |
| Laravel | Controller + Query Builder / DB::select con bindings |
| Django | View + ORM `annotate/aggregate` o `raw()` para lo complejo |
| Rails | Controller + Arel/`find_by_sql` |
| Go/Nest API | Endpoint `GET /dashboard/widgets/:id?from&to&granularity&…` |

La seguridad no cambia: el widget de plataforma exige rol admin; el de vendor filtra por `vendor_id` DE LA SESIÓN, jamás del query param.

## Performance

- **Índices**: en la columna de tiempo y en cada FK usada como segmento. Verificar con `EXPLAIN ANALYZE` — un dashboard lento se abandona en una semana.
- **Vistas materializadas** para agregados pesados (histórico de meses): `REFRESH MATERIALIZED VIEW CONCURRENTLY` con cron cada N minutos. El widget declara su frescura ("datos de hace ≤ 15 min") en el tooltip.
- **Cache corto** (30–60s) por combinación widget+filtros: absorbe los 20 usuarios que abren el dashboard a las 9am.
- **Límites duros**: todo ranking con `LIMIT`, toda serie con bucket — jamás un endpoint que pueda devolver filas ilimitadas.
- **Un request por widget**, no un mega-endpoint: los widgets cargan y fallan de forma independiente (y se cachean por separado).

## Antipatrones

- `SELECT *` + `groupBy` en JavaScript — la DB agrega órdenes de magnitud más rápido
- N+1: un query por punto de la serie
- Agregar sobre montos en float — los centavos son integers hasta el formateo final
- Bucket en la timezone del servidor — los "días" del negocio cortan a medianoche LOCAL del negocio
