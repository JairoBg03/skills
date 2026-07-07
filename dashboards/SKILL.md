---
name: dashboards
description: >
  Construye dashboards interactivos tipo Power BI DENTRO del producto: cross-filtering,
  drill-down, zoom temporal, layouts personalizables por usuario y selección de la gráfica
  correcta según los datos reales del sistema (schema/modelos). Se adapta al stack anfitrión:
  motor agnóstico (Apache ECharts) + integración detectada por proyecto. Anti-dashboard
  genérico de IA. Trigger: cuando el usuario pida un dashboard, panel de control, analytics,
  reportes, KPIs, métricas, gráficas interactivas, "tipo Power BI", "panel de administración
  con estadísticas", o pregunte qué gráficas usar para sus datos.
license: Apache-2.0
metadata:
  author: gentleman-programming
  version: "1.0"
---

## Cuándo usar

- El usuario quiere un dashboard dentro de su sistema (admin, vendor, operaciones)
- Pide gráficas interactivas: filtros, drill-down, comparación de períodos
- No sabe qué gráficas convienen para sus datos y quiere recomendación
- Quiere que cada usuario personalice su vista (widgets, layout)

**Cuándo NO**: analítica puramente interna, sin integración con los permisos ni la UX del producto, y con presupuesto mínimo → embeber Metabase/Superset (open source) es más barato. Esta skill es para dashboards que SON parte del producto.

## Decisión central: motor agnóstico, integración por stack

El dashboard se construye DENTRO del sistema anfitrión (hereda su auth, sus roles, su identidad visual). El motor de gráficas es **Apache ECharts**: vanilla JS, corre en cualquier stack, y trae de serie la interactividad tipo Power BI (dataZoom, brush, eventos de click para cross-filtering, drill-down, tooltips vinculados, canvas para miles de puntos).

| Pieza | Elección | Por qué | Alternativa descartada |
|-------|----------|---------|------------------------|
| Motor de gráficas | **Apache ECharts** | Agnóstico de framework, interactividad nativa (zoom, brush, eventos), theming completo, canvas para volumen | Chart.js/Recharts (el look "dashboard de IA": poca interactividad), D3 (potencia máxima, costo máximo — no para dashboards de cliente), Plotly (bundle pesado, estética difícil de escapar) |
| BI embebido | ❌ No para in-product | — | Metabase/Grafana/Power BI Embedded: otra infra, UX de iframe, permisos duplicados, licencias |
| Datos | **Agregación en la DB del sistema** | Postgres/MySQL agregan millones de filas en ms; el navegador no | Traer filas crudas y agregar en JS |
| Estado de filtros | **Store global + URL** | Compartir un link = compartir la vista exacta | Estado local por gráfica (dashboard descoordinado) |

## Paso 0 — detectar el stack anfitrión (siempre primero)

Leer el proyecto antes de proponer nada: `package.json`, `composer.json`, `go.mod`, `requirements.txt`, y el schema (Drizzle/Prisma, migrations, models).

| Señal detectada | Integración de ECharts |
|-----------------|------------------------|
| React / Next.js | Wrapper propio de ~30 líneas ([assets/widget-blueprint.md](assets/widget-blueprint.md)) — NO instalar `echarts-for-react` |
| Vue / Nuxt | `vue-echarts` |
| Angular | `ngx-echarts` |
| Svelte | `onMount` + `echarts/core` |
| Astro | Island `client:visible` + `echarts/core` |
| Server-rendered sin SPA (Laravel/Django/Rails) | Módulo JS vanilla montado por `data-widget` (patrón en el blueprint) |

Del schema se saca el **inventario de datos**: columnas de tiempo (`timestamptz`), estados (enums), montos (centavos), categorías (FKs), geo, medidas. Ese inventario alimenta la selección de gráficas.

## Flujo de trabajo (obligatorio, en orden)

1. **Preguntas de negocio** — CON el usuario: ¿qué decisiones toma con estos datos? Cada pregunta escrita = un widget. Sin pregunta, no hay gráfica. NO se empieza por "¿qué gráficos te gustan?".
2. **Inventario de datos** — recorrer schema/modelos y clasificar columnas (paso 0).
3. **Selección de gráficas** — [references/chart-selection.md](references/chart-selection.md): la pregunta + la forma del dato eligen el chart, no el gusto.
4. **Data layer** — [references/data-layer.md](references/data-layer.md): agregación en DB, contrato normalizado, mismos filtros para todos los widgets.
5. **Widgets interactivos** — [assets/widget-blueprint.md](assets/widget-blueprint.md) + [references/interactivity-patterns.md](references/interactivity-patterns.md): cross-filter, drill-down, zoom, comparación de períodos.
6. **Personalización** — layouts por usuario/rol guardados en DB, visibilidad de widgets por permiso.
7. **Auditoría** — checklist de abajo con datos reales (0 filas, pocas, 100k).

## Lista negra del dashboard genérico de IA

Si el resultado acumula 2+ de estos, se rediseña:

- Layout por defecto: 4 KPI cards arriba + línea + dona + tabla — sin que las preguntas de negocio lo pidan
- Dona/pie con más de 4 categorías (→ barras horizontales ordenadas)
- Paleta arcoíris: un color por serie "porque sí"
- Gauges/velocímetros decorativos
- KPIs sin comparación: "1,240 ventas" no dice nada; "+18% vs mes anterior" sí
- Gráficas "porque había datos" sin pregunta que respondan
- Auto-refresh cada 5s para datos que cambian una vez al día
- Tema propio que ignora la identidad visual del sistema

## Patrones críticos

- **El dashboard hereda la identidad del anfitrión**: tema ECharts generado desde los design tokens existentes (CSS variables). Nunca trae colores propios.
- **Una gráfica = una pregunta escrita**: el campo `question` es obligatorio en el contrato del widget. Si no se puede redactar, el widget sobra.
- **Agregación SIEMPRE en la DB**: al navegador llegan buckets, no filas.
- **Cross-filter global**: click en cualquier dimensión filtra TODOS los widgets. Es lo que separa un dashboard de una colección de gráficas.
- **KPI = valor + delta vs período comparable + sparkline**. Los tres o no es KPI.
- **Máximo 6–8 widgets por vista**; más preguntas → otra pestaña/vista, no más ruido.
- **Honestidad visual**: barras nacen en cero, nada de doble eje Y sin justificación, nada de 3D, top-N + "Otros" en rankings.
- **Color semántico consistente**: "cancelado" tiene EL MISMO color en todo el dashboard.
- **Estados por widget**: skeleton al cargar, mensaje útil en vacío, error con retry. Los tres, siempre.

## Checklist antes de entregar

- [ ] Cada widget tiene su `question` escrita y la responde de un vistazo
- [ ] Los filtros globales (rango, granularidad, segmentos) afectan al 100% de los widgets
- [ ] Estado de filtros serializado en la URL — la vista se comparte por link
- [ ] KPIs con comparación de período y dirección (↑↓ con color semántico)
- [ ] Tema heredado de los tokens del sistema (modo claro/oscuro si el anfitrión lo tiene)
- [ ] Queries agregadas revisadas con `EXPLAIN` — índices en timestamps y FKs
- [ ] Timezone correcta en los buckets (la del negocio, no la del servidor)
- [ ] Probado con 0 datos, pocos datos y 100k+ filas
- [ ] Widgets visibles según rol (vendor no ve métricas de plataforma)

## Comandos

```bash
pnpm add echarts                 # motor — siempre

# Solo según stack anfitrión:
pnpm add vue-echarts             # Vue/Nuxt
pnpm add ngx-echarts             # Angular
# React/Next: nada más — wrapper propio de 30 líneas (assets/widget-blueprint.md)
```

## Recursos

- **Templates**: [assets/widget-blueprint.md](assets/widget-blueprint.md) — motor con tree-shaking, tema desde tokens, contrato de widget, wrapper React y adapter vanilla
- **Guías**: [references/chart-selection.md](references/chart-selection.md) — qué gráfica para qué dato/pregunta; [references/data-layer.md](references/data-layer.md) — SQL de agregación, contrato de datos, performance; [references/interactivity-patterns.md](references/interactivity-patterns.md) — cross-filter, drill-down, zoom, layouts personalizables
