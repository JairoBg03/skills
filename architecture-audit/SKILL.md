---
name: architecture-audit
description: >
  Audita la arquitectura de software de un codebase en CUALQUIER stack (TS/JS, Python,
  Java/Kotlin, C#, Go, PHP, Ruby) y contra la arquitectura que el proyecto declare
  (hexagonal, clean, layered, MVC, feature-sliced, modular monolith, Active Record de
  framework full-stack, frontend por capas). Detecta incongruencias que no se ven a
  simple vista (puertos muertos, acoplamiento conceptual, reglas de negocio en la capa
  equivocada, fronteras transaccionales mixtas) y produce un plan de remediación por
  fases ordenado por ROI. Solo analiza — NUNCA corrige código durante la auditoría.
  Trigger: cuando el usuario pida "auditoría de arquitectura", "audita mi código",
  "revisa la arquitectura", "incongruencias arquitectónicas", "architecture audit",
  "deuda arquitectónica", o pida un plan para corregir hallazgos de arquitectura.
license: Apache-2.0
metadata:
  author: gentleman-programming
  version: "1.1"
---

## Cuándo usar

- El usuario pide evaluar si su código respeta la arquitectura que dice tener.
- El usuario sospecha deuda arquitectónica pero no sabe dónde está.
- Después de un refactor grande, para verificar que las fronteras siguen intactas.
- El usuario pide un plan de remediación a partir de hallazgos de arquitectura.

**NO usar para**: review de un diff/PR (usar code-review), bugs funcionales, o auditoría de seguridad.

## Patrones críticos

1. **ANÁLISIS ≠ CORRECCIÓN.** Durante la auditoría no se toca ni una línea de código. El entregable es el informe (y el plan, si lo piden). Corregir es otra tarea que el usuario debe pedir explícitamente.
2. **Toda afirmación necesita evidencia `archivo:línea`.** Un hallazgo sin ruta concreta no existe. Nunca afirmar "probablemente hay X" — verificarlo con grep/lectura antes de escribirlo.
3. **Auditar contra la arquitectura que el proyecto DECLARA**, no contra la favorita del auditor. En frameworks full-stack (Rails, Django, Laravel) el patrón Active Record ES la arquitectura declarada — reportarlo como violación es auditar contra la preferencia propia; ahí se audita cohesión, dónde viven las reglas y consistencia. Si el proyecto no declara nada, auditar contra principios universales (dirección de dependencias, cohesión, una sola fuente de verdad por regla).
4. **Clasificar cada hallazgo en tres niveles** — la diferencia entre violación y decisión defendible es lo que da credibilidad al informe:
   - `OK` — cumple; decirlo explícitamente (un informe solo-negativo miente por omisión).
   - `INCONGRUENCIA` — viola la arquitectura declarada; con gravedad (grave/media/menor).
   - `DISCUTIBLE` — decisión con tradeoffs, defendible; señalar que es una decisión, no un accidente (p. ej. anotaciones JPA en entidades, pydantic como value objects, Zod en domain — si el proyecto lo declara así).
5. **Greps decisivos ANTES de leer archivos.** La dirección de dependencias se verifica con 3-4 greps baratos, no leyendo 50 archivos. Leer viene después, para lo que el grep no puede ver.
6. **Fan-out en paralelo por capa.** Un agente Explore por capa (domain, application, infrastructure/api, ui…) lanzados en un solo bloque, cada uno con preguntas concretas y contrato de salida obligatorio (ver Fase 3). El orquestador sintetiza; no re-explora lo delegado. *Sin sub-agentes disponibles: mismo banco de preguntas, capa por capa en secuencia — el contrato de salida no cambia.*
7. **Consultar la memoria del proyecto antes de proponer unificaciones.** Lo que parece duplicación puede ser divergencia intencional (p. ej. dos listas de estados distintas a propósito). Si hay memoria/docs/git blame que lo expliquen, el plan debe respetarlo.
8. **En monorepos, auditar por unidad desplegable** (`apps/*`, `packages/*` con manifest propio). Cada app tiene su veredicto; los paquetes compartidos se auditan una vez. Un solo informe global de un monorepo mezcla arquitecturas distintas y no le sirve a nadie.

## Flujo de trabajo

### Fase 1 — Reconocimiento: stack y arquitectura declarada (barato, inline)

Detectar el stack por manifests (`package.json`, `pyproject.toml`, `go.mod`, `pom.xml`/`build.gradle`, `*.csproj`, `composer.json`, `Gemfile`) y la arquitectura por señales:

| Señal en el árbol | Arquitectura probable |
|---|---|
| `domain/` + `application/` + `infrastructure`/`adapters` | Hexagonal / Clean |
| `features/` o `modules/` con estructura interna homogénea | Feature-sliced / modular monolith |
| `controllers/` + `models/` + `views/` | MVC clásico |
| `app/Models` + `app/Http/Controllers` | Laravel (Active Record + MVC) |
| apps con `models.py`/`views.py` | Django (Active Record por apps) |
| `components/` + `hooks/`/`composables/` + `services/`/`api/` | Frontend por capas |
| `apps/` + `packages/` con manifests propios | Monorepo → aplicar patrón crítico 8 |

Cruzar con lo que DICE el proyecto (README, CLAUDE.md, ADRs, docs). Si estructura y declaración no coinciden, ese ya es el primer hallazgo. Identificar también qué frameworks/libs son "infraestructura" en ESTE stack (ORM, HTTP, PDF, SDKs, colas…).

### Fase 2 — Greps decisivos de dirección de dependencias (inline)

| Arquitectura | Qué buscar | Violación si aparece |
|---|---|---|
| Hexagonal/Clean | imports de `infrastructure`/`adapters`/`api` dentro de `domain/` y `application/` | dependencia hacia afuera |
| Hexagonal/Clean | señales de infraestructura del stack (tabla de abajo) en capas internas | fuga de framework |
| Layered/MVC | capa inferior importando superior (`models` importando `views`/`controllers`) | inversión de capas |
| Feature-sliced / modular monolith | imports entre features/módulos hermanos sin pasar por `shared/` o el API público del módulo (`index.ts`, `__init__.py`, package exports) | acoplamiento lateral |
| Frontend por capas | componentes UI importando el cliente HTTP/SDK directo; reglas de negocio dentro de componentes | presentación acoplada a datos |
| Event-driven | domain publicando en el bus concreto (Kafka/Rabbit/SQS) sin puerto | fuga de mensajería |
| Cualquiera | ciclos entre módulos top-level (`madge --circular`, `pydeps --show-cycles`, `go vet`, `jdeps`) | ciclo |

**Señales de fuga por stack** (imports que NO deben aparecer en capas internas):

| Stack | Señales |
|---|---|
| TS/JS | `prisma`, `typeorm`, `drizzle-orm`, `mongoose`, `express`, `fastify`, `next/*`, `axios`/`fetch`, `react` (en domain) |
| Python | `sqlalchemy`, `django.db`, `fastapi`, `flask`, `requests`, `boto3` (`pydantic`: DISCUTIBLE si es la forma declarada de value objects) |
| Java/Kotlin | `org.springframework.*`, `org.hibernate`, `jakarta.persistence` (anotaciones JPA en entidades: DISCUTIBLE si es decisión declarada) |
| C#/.NET | `Microsoft.EntityFrameworkCore`, `Microsoft.AspNetCore`, atributos de EF en el dominio |
| Go | `gorm.io`, `database/sql`, `net/http` en packages de dominio |
| PHP | `Illuminate\*` fuera de infra (en Laravel puro: auditar contra Active Record, no contra hexagonal), `Doctrine\ORM` en dominio |
| Ruby | `ActiveRecord::Base` como base del dominio (en Rails ES el patrón — auditar cohesión, no la herencia) |

Incluir también los matches solo-de-tipos (`TYPE_CHECKING` en Python, `import type` en TS): no rompen runtime pero SÍ acoplan el contrato de tipos (hallazgo menor, no descartarlo).

### Fase 3 — Fan-out por capa (agentes Explore en paralelo, un solo bloque)

Prompt de cada agente DEBE incluir: (a) preguntas concretas por capa — ver
[references/layer-questions.md](references/layer-questions.md); (b) el catálogo de
hallazgos no evidentes de abajo; (c) el contrato de salida: *"informe estructurado con
evidencia archivo:línea, cada hallazgo clasificado OK / INCONGRUENCIA / DISCUTIBLE,
incluye conteos (nº de casos que cumplen vs violan)"*. Los conteos importan: "185/187
use cases cumplen" es un veredicto; "algunos cumplen" es ruido. En monorepos: agentes
por unidad desplegable × capa.

### Fase 4 — Catálogo de errores que NO se ven a simple vista

Esta es la lista de caza. Los greps de Fase 2 no los detectan; hay que buscarlos a propósito:

| # | Hallazgo oculto | Cómo detectarlo |
|---|---|---|
| 1 | **Puerto/interfaz muerto** — la abstracción existe pero nadie la implementa o inyecta; el código usa la clase concreta | grep del nombre de cada interfaz: si solo aparece en su definición, está muerta |
| 2 | **Acoplamiento conceptual por type hints** — import solo-de-tipos (`TYPE_CHECKING`/`import type`) con la clase concreta en la firma pública | grep de los imports de tipos + revisar qué tipo nombra el constructor |
| 3 | **Frontera transaccional mixta** — commit/save disperso entre capas (a veces el use case, a veces el controller) | grep `commit(`/`save(`/`flush(`/`SaveChanges(` por capa y comparar dueños |
| 4 | **Reglas de negocio enterradas en queries** — listas de estados, umbrales, roles hardcodeados dentro de repositorios/DAOs/scopes | leer los métodos de repo con nombres de negocio (`has_active_*`, `can_*`, `is_eligible_*`) |
| 5 | **Traducción de errores duplicada** — el mismo error de dominio mapeado a códigos HTTP distintos según el endpoint; sin handler central | contar `except`/`catch` por controller; grep del registro de exception handlers |
| 6 | **La excepción del patrón** — 1 archivo que hace distinto lo que sus 100+ hermanos hacen igual (otra lib de validación, otro estilo de DTO, otro acceso a datos) | comparar firmas/imports agregados entre archivos del mismo tipo |
| 7 | **Dominio anémico estructuralmente correcto** — dependencias impecables pero entidades espejo 1:1 de la BD sin invariantes; la estructura pasa el examen, la semántica no | muestrear entidades: ¿métodos de negocio? ¿validaciones? ¿todo Optional/nullable? |
| 8 | **Singleton de config en capas internas** — use cases leyendo `settings`/`process.env`/`os.environ` global en vez de recibir parámetros | grep de acceso a config/env en application/domain |
| 9 | **Directorios placeholder muertos** — carpetas de la arquitectura ideal que quedaron vacías (señal de intención abandonada) | `find -type d -empty` |
| 10 | **Responsabilidad de presentación dispersa** — conversión dominio→response hecha inline en unos endpoints, con helpers en otros, sin patrón | muestrear cómo cada controller construye su response |
| 11 | **Adaptador huérfano de abstracción** — el único servicio de infraestructura (logging, métricas, email) que se llama directo sin puerto, cuando todos sus pares lo tienen | listar adaptadores vs listar puertos; buscar el que falta |
| 12 | **Divergencia intencional no documentada** — dos constantes/listas casi iguales que parecen bug de duplicación pero difieren a propósito | antes de reportar como duplicación, buscar comentarios/memoria/git blame |
| 13 | **DTO de frontera reutilizado como modelo interno** — el schema del request/response (o el tipo generado del ORM) circulando por domain/application como si fuera la entidad | seguir el tipo del handler hacia adentro: ¿cuántas capas cruza sin mapearse? |
| 14 | **Módulos que comparten estado por debajo** — dos features/módulos "independientes" leyendo/escribiendo las mismas tablas o el mismo store global sin contrato | mapear tabla→módulos que la tocan; en frontend, store global → quién muta qué |

### Fase 5 — Informe

Estructura obligatoria (plantilla completa en [assets/report-template.md](assets/report-template.md)):
1. **Veredicto general primero** (una frase honesta: ¿la arquitectura es real o decorativa?).
2. Lo que está BIEN (con evidencia — se lo ganó).
3. Incongruencias por gravedad 🔴/🟠/🟡 con `archivo:línea` y POR QUÉ viola la arquitectura.
4. Discutibles (decisión + tradeoff, sin prescribir).
5. Tabla resumen + orden de remediación sugerido por ROI.

### Fase 6 — Plan de remediación (solo si el usuario lo pide)

Reglas del plan (plantilla en [assets/report-template.md](assets/report-template.md)):
- **Orden por ROI** (impacto/esfuerzo), no por gravedad: lo barato-y-grande primero.
- **Cada fase deja el sistema funcionando** — nada de big-bang; lotes con commit y tests verdes por lote.
- **Verificación explícita por fase** (qué tests, qué comando, quién lo corre).
- **Una fase de guardrails**: tests de arquitectura en CI que conviertan las reglas en algo que el CI defiende — el candado, no solo la puerta. Usar la herramienta nativa del stack: `dependency-cruiser`/`eslint-plugin-boundaries` (TS/JS), `import-linter` (Python), `ArchUnit` (Java/Kotlin), `NetArchTest` (C#), `go-arch-lint` (Go), `deptrac` (PHP) — o grep/AST en CI si no hay ninguna.
- **Diferir conscientemente**: lista explícita de lo que NO entra y por qué (churn > beneficio). Anotado ≠ olvidado.
- **Lo estratégico se separa** (p. ej. enriquecer un dominio anémico): regla-hacia-adelante para código nuevo en vez de migración retroactiva masiva.
- Verificar riesgos contra la memoria del proyecto (divergencias intencionales, entornos donde no corren los tests).

## Comandos

Ejemplos en bash; desde un agente, preferir sus tools Glob/Grep (multiplataforma — en Windows `find`/`grep` solo existen bajo Git Bash).

```bash
# Mapa de capas
find src -maxdepth 2 -type d | sort

# Dirección de dependencias — adaptar rutas/alias al proyecto
grep -rn "from app.infrastructure" app/domain app/application                        # Python
grep -rnE "from ['\"](@/)?\S*(infrastructure|adapters)" src/domain src/application   # TS/JS
grep -rn "import com.acme.infrastructure" src/main/java/com/acme/domain              # Java
grep -rn "using Acme.Infrastructure" src/Acme.Domain                                 # C#

# Fugas de framework en capas internas (señales de la tabla por stack)
grep -rnE "(sqlalchemy|fastapi|flask)" app/domain app/application                    # Python
grep -rnE "from ['\"](prisma|typeorm|drizzle-orm|axios|express)" src/domain          # TS/JS

# Ciclos entre módulos
npx madge --circular src          # JS/TS
pydeps --show-cycles app          # Python

# Puertos muertos: por cada interfaz, contar usos fuera de su definición
grep -rn "NombreDelPuerto" src | grep -v "class NombreDelPuerto\|interface NombreDelPuerto"

# Dueño de la transacción por capa
grep -rnE "\.(commit|save|flush|SaveChanges)\(" <capa-api> <capa-application>

# Directorios muertos
find src -type d -empty
```

## Recursos

- **Templates**: [assets/report-template.md](assets/report-template.md) — estructura del informe y del plan de remediación.
- **Referencia**: [references/layer-questions.md](references/layer-questions.md) — banco de preguntas por capa (incluye UI/frontend y módulos/features) para los agentes de exploración.
