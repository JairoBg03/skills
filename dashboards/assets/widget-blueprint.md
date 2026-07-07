# Blueprint de widget

Anatomía completa: motor con tree-shaking, tema heredado de los tokens del sistema,
contrato de widget, wrapper React (referencia) y adapter vanilla para stacks server-rendered.

## 1. Motor — solo lo que se usa

```ts
// shared/dashboard/engine.ts
import * as echarts from "echarts/core";
import { BarChart, LineChart, PieChart, ScatterChart, HeatmapChart, FunnelChart } from "echarts/charts";
import {
  GridComponent, TooltipComponent, LegendComponent,
  DataZoomComponent, DatasetComponent, VisualMapComponent,
} from "echarts/components";
import { CanvasRenderer } from "echarts/renderers";

echarts.use([
  BarChart, LineChart, PieChart, ScatterChart, HeatmapChart, FunnelChart,
  GridComponent, TooltipComponent, LegendComponent,
  DataZoomComponent, DatasetComponent, VisualMapComponent,
  CanvasRenderer,
]);

export { echarts };
```

## 2. Tema — heredado de los tokens del anfitrión, nunca propio

```ts
// shared/dashboard/theme.ts
const cssVar = (name: string) =>
  getComputedStyle(document.documentElement).getPropertyValue(name).trim();

export function registerAppTheme() {
  const reduced = matchMedia("(prefers-reduced-motion: reduce)").matches;
  echarts.registerTheme("app", {
    color: [cssVar("--color-accent"), cssVar("--color-ink-soft"), cssVar("--color-accent-soft")],
    backgroundColor: "transparent",
    textStyle: { fontFamily: cssVar("--font-body") || "inherit", color: cssVar("--color-ink") },
    animation: !reduced,
  });
}
// Si el anfitrión tiene modo claro/oscuro: re-registrar y re-crear charts al cambiar el tema.
```

## 3. Contrato del widget

```ts
// shared/dashboard/types.ts
export type WidgetDef = {
  id: string;
  title: string;
  question: string;                 // OBLIGATORIA: la pregunta de negocio que responde
  minRole?: string;                 // visibilidad por rol
  fetch: (f: DashboardFilters) => Promise<WidgetData>;
  toOption: (data: WidgetData, f: DashboardFilters) => EChartsOption;
  crossFilterDim?: string;          // dimensión que emite al hacer click
  drillDown?: { dim: string; child: string }[];
};
```

`fetch` llama al endpoint/action del stack anfitrión; `toOption` es puro (testeable sin DOM).

## 4. Wrapper React (~30 líneas — por esto no hace falta librería)

```tsx
// shared/dashboard/chart.tsx
"use client";
import { useEffect, useRef } from "react";
import { echarts } from "./engine";
import type { EChartsOption, ECharts } from "echarts/core";

type Props = { option: EChartsOption; onEvents?: Record<string, (p: unknown) => void> };

export function Chart({ option, onEvents }: Props) {
  const el = useRef<HTMLDivElement>(null);
  const chart = useRef<ECharts>(null);

  useEffect(() => {
    chart.current = echarts.init(el.current!, "app");
    const ro = new ResizeObserver(() => chart.current?.resize());
    ro.observe(el.current!);
    return () => { ro.disconnect(); chart.current?.dispose(); };
  }, []);

  useEffect(() => {
    const c = chart.current!;
    c.setOption(option, { notMerge: true });
    c.off("click");
    if (onEvents) Object.entries(onEvents).forEach(([ev, fn]) => c.on(ev, fn));
  }, [option, onEvents]);

  return <div ref={el} className="h-full w-full" />;
}
```

## 5. Widget conectado al store de filtros (cross-filter incluido)

```tsx
// shared/dashboard/widget.tsx
export function Widget({ def }: { def: WidgetDef }) {
  const { filters, toggleSegment } = useDashboardFilters(); // store global + URL sync
  const { data, isLoading, error, refetch } = useWidgetData(def.id, filters, def.fetch);

  if (isLoading) return <WidgetSkeleton title={def.title} />;
  if (error) return <WidgetError title={def.title} onRetry={refetch} />;
  if (!data?.rows.length) return <WidgetEmpty title={def.title} question={def.question} />;

  return (
    <section aria-label={def.title}>
      <header title={def.question}>{def.title}</header>
      <Chart
        option={def.toOption(data, filters)}
        onEvents={
          def.crossFilterDim
            ? { click: (p: any) => toggleSegment(def.crossFilterDim!, p.name) }
            : undefined
        }
      />
    </section>
  );
}
```

## 6. Ejemplo completo: ventas en el tiempo

```ts
// modules/analytics/widgets/sales-over-time.ts
export const salesOverTime: WidgetDef = {
  id: "sales-over-time",
  title: "Ventas",
  question: "¿Las ventas de este período crecen respecto al anterior?",
  fetch: (f) => fetchWidget("sales-over-time", f), // action/endpoint: authz → Zod → SQL → WidgetData
  toOption: (data) => ({
    dataset: { source: data.rows },
    xAxis: { type: "time" },
    yAxis: { type: "value" },
    dataZoom: [{ type: "inside" }],
    tooltip: { trigger: "axis" },
    series: [{ type: "line", encode: { x: "bucket", y: "revenue" }, showSymbol: false }],
  }),
};
```

## 7. Adapter vanilla — stacks server-rendered (Laravel/Django/Rails)

El MISMO contrato, sin framework de frontend:

```html
<div data-widget="sales-over-time" data-endpoint="/dashboard/widgets/sales-over-time" style="height:320px"></div>

<script type="module">
  import { echarts } from "/js/dashboard/engine.js";
  import { registerAppTheme } from "/js/dashboard/theme.js";
  import { widgetOptions } from "/js/dashboard/widgets.js"; // mapa id → toOption

  registerAppTheme();
  const filters = Object.fromEntries(new URLSearchParams(location.search)); // filtros en URL

  document.querySelectorAll("[data-widget]").forEach(async (el) => {
    const res = await fetch(`${el.dataset.endpoint}?${new URLSearchParams(filters)}`);
    const data = await res.json(); // WidgetData
    const chart = echarts.init(el, "app");
    chart.setOption(widgetOptions[el.dataset.widget](data, filters));
    new ResizeObserver(() => chart.resize()).observe(el);
  });
</script>
```

El cross-filter en vanilla actualiza la URL (`history.pushState` + re-fetch de todos los `[data-widget]`) — misma semántica, cero framework.

## 8. Registry y layout

```ts
// modules/analytics/registry.ts
export const WIDGETS: WidgetDef[] = [salesOverTime, ordersFunnel, topProducts, ordersHeatmap];

// La vista arma el grid desde el layout del usuario (dashboard_layouts en DB),
// filtrando por rol: WIDGETS.filter(w => !w.minRole || hasRole(session, w.minRole))
```
