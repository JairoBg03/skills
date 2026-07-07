# Plantilla — Informe de auditoría

```markdown
# Auditoría de Arquitectura — {proyecto}

**Stack y arquitectura declarada:** {stack detectado + qué arquitectura pretende el
proyecto y dónde lo declara (estructura, README, docs). Si estructura y declaración
no coinciden, decirlo aquí.}

**Veredicto general:** {una frase honesta: ¿la arquitectura declarada es real o decorativa?
Incluir el dato más fuerte a favor, con conteo: "N de M módulos cumplen X".}

## Lo que está bien
{Lista con evidencia archivo:línea. Obligatorio — un informe solo-negativo miente por omisión.}

## 🔴 Incongruencias graves
### {n}. {Título con nombre propio del problema}
{Qué es, evidencia archivo:línea, POR QUÉ viola la arquitectura declarada, y el dato
agravante si existe (p. ej. "el puerto correcto existe pero está muerto").}

## 🟠 Incongruencias medias
{Mismo formato. Aquí suele ir lo estructuralmente legal pero semánticamente débil.}

## 🟡 Menores
{Lista compacta, un bullet por hallazgo con archivo:línea.}

## Discutibles
{Decisiones con tradeoffs. Formato: qué se decidió, qué se gana, qué se pierde,
y la frase clave: "es una decisión defendible SI es consciente".}

## Resumen
| Área | Estado | Evidencia |
|---|---|---|
| Dirección de dependencias | ✅/⚠️/🔴 | |
| Puertos y adaptadores | | |
| Fronteras entre módulos/features | | |
| Transacciones | | |
| Manejo de errores | | |
| Dominio | | |
| Presentación/UI | | |

{Filas según apliquen al proyecto — un frontend puro no tiene fila de transacciones,
un backend puro no tiene fila de UI.}

{Cierre: orden de remediación sugerido por ROI, en una frase. NO corregir nada.}
```

# Plantilla — Plan de remediación

```markdown
# Plan de Implementación — Remediación de Arquitectura

{Nota inicial: qué NO toca el plan (BD, API pública...) y regla de verificación
(quién corre los tests y dónde).}

## Fase {n} — {Nombre} {🔴/🟠/🟡} *(esfuerzo: S/M/L · impacto: alto/medio/bajo)*
**Objetivo:** {una frase}
1. {Pasos concretos con archivos destino}
2. {Orden interno: del módulo más chico al más grande, un commit por lote}
**Riesgo:** {qué puede salir mal y cómo se acota}
**Verificación:** {comando/tests específicos}

## Fase Guardrails — Tests de arquitectura
{Convertir las reglas ya corregidas en algo que el CI defiende: la diferencia entre
un plano y una inspección de obra. Siempre incluir esta fase, con la herramienta
nativa del stack: dependency-cruiser / eslint-plugin-boundaries (TS/JS),
import-linter (Python), ArchUnit (Java/Kotlin), NetArchTest (C#), go-arch-lint (Go),
deptrac (PHP) — o grep/AST en CI si no hay ninguna.}

## Diferido conscientemente
{Lista de lo que NO entra y por qué (churn > beneficio). Anotado ≠ olvidado.}

## Fuera de alcance (estratégico)
{Lo que es un proyecto en sí mismo (p. ej. enriquecer dominio anémico):
regla-hacia-adelante para código nuevo en lugar de migración retroactiva.}

## Resumen ejecutivo
| Fase | Qué | Tamaño | Depende de |
|---|---|---|---|
```

## Reglas del plan (recordatorio)

- Orden por **ROI**, no por gravedad: barato-y-grande primero.
- Cada fase deja el sistema **funcionando**; nada de big-bang.
- Antes de proponer unificar duplicados: verificar en memoria del proyecto / git blame
  si la divergencia es **intencional**.
- Cambios de esquema de BD: si el proyecto tiene regla de sincronización
  (schema + migración + seed), el plan la referencia explícitamente.
