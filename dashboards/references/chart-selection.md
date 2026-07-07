# Selección de gráficas

La gráfica la eligen DOS cosas: la pregunta de negocio y la forma del dato. Nunca el gusto.

## Por pregunta de negocio

| La pregunta empieza con… | Gráfica | Notas |
|--------------------------|---------|-------|
| "¿Cómo evoluciona…?" | Línea (área si es acumulado/volumen) | Granularidad automática según rango |
| "¿Cuál vende/rinde más…?" | Barras HORIZONTALES ordenadas por valor | Top-N + "Otros"; nunca orden alfabético |
| "¿De qué se compone…?" | Barras apiladas (100% si importa la proporción) | Dona SOLO con ≤ 4 partes que suman un todo |
| "¿Cómo se distribuye…?" | Histograma / boxplot | Ticket promedio esconde; la distribución muestra |
| "¿Se relacionan X e Y?" | Scatter | Tamaño de punto = tercera medida, con leyenda |
| "¿Dónde se pierde la gente?" | Embudo (funnel) | Directo de los estados de la entidad |
| "¿Dónde pasa?" | Mapa (puntos o densidad) | Solo si hay decisión geográfica que tomar |
| "¿Cuándo pasa?" (patrón horario/semanal) | Heatmap día × hora | Oro para delivery y reservas |
| "¿Va bien o mal AHORA?" | KPI: valor + delta vs período + sparkline | Los tres elementos o no es KPI |
| "¿Cómo fluye X hacia Y?" | Sankey | Solo con flujos reales multi-etapa; suele sobrar |

## Por forma del dato (del inventario del schema)

| Dato disponible | Gráfica recomendada |
|-----------------|---------------------|
| `timestamptz` + monto/conteo | Serie temporal agregada por bucket |
| Enum de estados con ciclo de vida | Embudo (conversión) o barras por estado (foto actual) |
| FK a categoría + medida | Barras horizontales top-N |
| Dos medidas numéricas por entidad | Scatter |
| Geo (`point`/lat-lng) + medida | Mapa de densidad o puntos |
| `timestamptz` solo (eventos) | Heatmap calendario u hora × día |
| Medida + objetivo/meta | Barra de progreso o bullet chart — NO gauge |

## Reglas de honestidad visual (no negociables)

- Barras SIEMPRE desde cero. Una barra truncada miente por diseño.
- Las líneas pueden truncar eje si se señala visualmente — pero primero preguntarse por qué haría falta.
- Doble eje Y: prohibido salvo dos unidades genuinamente distintas (ingresos + % conversión), y aun así considerar dos gráficas.
- Rankings ordenados por valor; el eje alfabético es para buscar, no para comparar.
- Etiquetas directas > leyenda cuando hay ≤ 4 series.
- Nada de 3D. Nunca. La perspectiva distorsiona la comparación.

## Color

- **El color viene de los tokens del sistema anfitrión** — el dashboard no trae paleta propia.
- 1 color base para series neutras + el acento del sistema para LO destacado. Resaltar todo = no resaltar nada.
- **Secuencial** (claro→oscuro del mismo hue) para magnitudes; **divergente** (dos hues con centro neutro) para desviaciones +/−; **categórico** máximo 6–8 antes de agrupar en "Otros".
- Estados semánticos fijos y globales: éxito/completado, alerta/pendiente, error/cancelado — el mismo color en cada widget.
- Accesibilidad: rojo/verde nunca como único canal — acompañar con ícono, posición o etiqueta (↑ ↓).

## Errores que delatan un dashboard genérico

- Dona de 9 categorías con leyenda que no cabe → barras horizontales
- "Promedio" como único agregado (esconde la distribución) → percentiles o histograma
- Línea con 2 puntos → KPI con delta
- Mapa porque los datos tienen dirección, sin decisión geográfica detrás → tabla o barras por zona
- Serie temporal con granularidad fija (siempre por día) → granularidad según rango seleccionado
