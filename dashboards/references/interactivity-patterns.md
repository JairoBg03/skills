# Patrones de interactividad — lo que hace "Power BI" a un dashboard

Un dashboard es interactivo cuando el usuario RESPONDE SUS PROPIAS PREGUNTAS sin pedir un reporte nuevo. Estos son los patrones, en orden de impacto.

## 1. Estado global de filtros (la columna vertebral)

Un único store (`DashboardFilters`: rango, granularidad, segmentos) del que TODOS los widgets leen. Cambia el store → refetch de todos.

- **Sincronizado a la URL** (`?from=…&to=…&seg.storeId=…`): compartir un link = compartir la vista exacta. También da back/forward gratis.
- Presets de rango: hoy, 7d, 30d, mes actual, trimestre — y custom.
- **Granularidad automática** según rango (el usuario no debería elegirla a mano):

| Rango | Bucket |
|-------|--------|
| ≤ 2 días | hora |
| ≤ 60 días | día |
| ≤ 12 meses | semana |
| más | mes |

## 2. Cross-filtering (el patrón Power BI por excelencia)

Click en una barra/segmento → se agrega como segmento global → todos los widgets se re-consultan filtrados.

```ts
// el widget declara qué dimensión emite
chart.on("click", (params) => {
  toggleSegment(def.crossFilterDim!, params.name); // click de nuevo = quitar filtro
});
```

Reglas:
- Chips visibles de filtros activos con "×" para quitar y "limpiar todo" — el usuario SIEMPRE sabe qué está filtrado.
- El widget que originó el filtro resalta la serie seleccionada y atenúa el resto (`emphasis`/`blur` en ECharts) en lugar de filtrarse a sí mismo.
- Segmentos componen con AND (`tienda X` + `estado entregado`).

## 3. Drill-down

Jerarquías declaradas en el contrato del widget, con breadcrumb para volver:

```ts
drillDown: [
  { dim: "category", child: "product" },   // click en categoría → top productos de esa categoría
]
```

En series temporales el drill-down es de granularidad: click en el bucket "marzo" → rango = marzo, bucket = día.

## 4. Zoom y brush temporal

- `dataZoom` inside (rueda/pinch) + slider en la gráfica temporal principal.
- El zoom ACTUALIZA el rango global — es otra forma de filtrar, no un efecto local.
- `brush` para seleccionar un tramo y compararlo (promedio del tramo vs total).

## 5. Comparación de períodos

Toggle "vs período anterior" en la vista: la serie previa se dibuja como línea fantasma (mismo hue, 40% de opacidad, punteada) y los KPIs muestran el delta. Comparar contra el MISMO tipo de período (lun–dom vs lun–dom, no 28 días vs 31).

## 6. Tooltips y ejes vinculados

- Series temporales relacionadas: `axisPointer` con `link: [{ xAxisIndex: 'all' }]` (o `echarts.connect`) — hover en una muestra el mismo instante en todas.
- Tooltip con contexto: valor + % del total + delta vs período, no solo el número.

## 7. Personalización por usuario (dashboards "customizables")

Registry de widgets + layout guardado en la DB del sistema:

```sql
CREATE TABLE dashboard_layouts (
  user_id       uuid NOT NULL REFERENCES users(id),
  dashboard_key text NOT NULL,           -- 'admin-overview', 'vendor-sales'
  layout        jsonb NOT NULL,          -- [{ widgetId, x, y, w, h, visible }]
  updated_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, dashboard_key)
);
```

- El registry define QUÉ widgets existen y `minRole` de cada uno; el layout define cuáles ve este usuario y dónde.
- Layout por defecto por ROL (el vendor y el admin no parten de la misma vista) + "restaurar vista por defecto".
- Drag & drop y resize: CSS Grid + una librería pequeña del stack anfitrión (`dnd-kit` en React) — o solo mostrar/ocultar + reordenar, que cubre el 80% del valor con el 20% del esfuerzo. Empezar por eso.

## 8. Frescura de datos

- Por defecto: botón de refresh + timestamp "actualizado hace 2 min". La mayoría de métricas de negocio NO necesitan streaming.
- Tiempo real solo para lo operativo (pedidos activos AHORA): refetch por intervalo corto o el `RealtimePort` del sistema si existe.
- Cada widget declara su frescura; las vistas materializadas la muestran en el tooltip del título.

## 9. Export

- PNG por gráfica: `chart.getDataURL()` — gratis con ECharts.
- CSV por widget: el `WidgetData` normalizado SE CONVIERTE directo — el export sale del contrato, no de otra query.

## Performance de interacción

- Renderer canvas (default) y `echarts/core` con tree-shaking — solo los charts usados.
- Widgets fuera del viewport: lazy render (IntersectionObserver) — un dashboard de 8 widgets no dispara 8 queries al abrir.
- Debounce de 250–400ms al arrastrar sliders antes del refetch.
- `prefers-reduced-motion`: `animation: false` en la opción base del tema.
