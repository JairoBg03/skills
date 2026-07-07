# Banco de preguntas por capa (para agentes de exploración)

Cada agente recibe las preguntas de SU capa + el catálogo de hallazgos ocultos del SKILL.md
+ el contrato de salida (evidencia archivo:línea, OK/INCONGRUENCIA/DISCUTIBLE, conteos).
Adaptar nombres de capas al estilo del proyecto (domain/core, application/services,
infrastructure/adapters, api/controllers/routers, components/pages).

En frameworks full-stack (Rails/Django/Laravel) sin capas explícitas: las preguntas de
DOMAIN se aplican a los models (¿tienen las reglas o son anémicos con la lógica en
controllers/views?), las de INFRASTRUCTURE a controllers y jobs.

## Capa DOMAIN (o equivalente: core, entities, model, models de framework)

1. ¿Las entidades tienen comportamiento (métodos de negocio, invariantes, validaciones en
   constructor) o son bolsas de datos anémicas? Muestrear 6-8 de distintos subdominios.
   ¿Cuántas del total tienen lógica?
2. ¿El modelo refleja la BD 1:1 (nombres de columnas, IDs planos, todo nullable/Optional)
   o es un modelo de dominio real (value objects, agregados, enums propios)?
3. Servicios y políticas de dominio: ¿son lógica pura sin I/O? ¿Importan algo de afuera?
4. Excepciones: ¿jerarquía propia por contexto? ¿Se cuela alguna excepción de framework
   (HTTPException y similares)? ¿Nomenclatura consistente?
5. ¿Hay directorios vacíos o placeholder?
6. ¿Quién importa la config global (`settings`, `env`, `process.env`)? Domain no debería.
7. Contar entidades totales vs entidades con comportamiento.
8. ¿Algún tipo generado (ORM, OpenAPI, GraphQL codegen) usado COMO entidad de dominio?

## Capa APPLICATION (o equivalente: use cases, services, handlers, commands)

1. ¿Existen puertos/interfaces? ¿De qué tipo (ABC, Protocol, interface, trait)? ¿Organizados cómo?
2. Muestrear 6-8 constructores de use cases de distintos subdominios: ¿reciben abstracciones
   o clases concretas de infraestructura? Dar el conteo agregado (N de M usan abstracción).
3. Buscar imports de infraestructura, incluidos los solo-de-tipos (`TYPE_CHECKING`,
   `import type`); si el type hint público nombra la clase concreta, es acoplamiento conceptual.
4. DTOs de entrada/salida: ¿records/dataclasses propios, entidades de dominio, o schemas
   del framework de la API? ¿Hay UN archivo que use una lib distinta al resto?
5. ¿Hay lógica de negocio pura (constantes de reglas, cardinalidades, umbrales) declarada
   en el módulo del use case que debería vivir en domain?
6. ¿Quién es dueño de la transacción (commit/save/SaveChanges)? ¿Es consistente?
7. Tamaño: nº de use cases por subdominio, los 5 archivos más grandes.

## Capa INFRASTRUCTURE (adapters, repositories, api/controllers, jobs)

1. Repositorios: ¿implementan los puertos o son clases sueltas? ¿Devuelven entidades de
   dominio vía mappers o modelos ORM crudos? ¿Devuelven tipos ad-hoc (tuplas) sin contrato?
2. ¿Hay reglas de negocio dentro de repos/scopes? Leer los métodos con nombre de negocio
   (`has_active_*`, `can_*`, `count_*_eligible`) — listas de estados/roles hardcodeadas.
3. Mappers: ¿estrategia única o conviven mapeo manual y reflexivo/mágico?
4. Controllers/routers: ¿delegan a use cases o hacen queries directas a la sesión/ORM?
   ¿Crean entidades y deciden reglas? ¿Hacen commit? Listar cada sitio con línea.
5. ¿Dónde se convierte dominio → response? ¿Router inline, helpers, presenter dedicado?
6. Manejo de errores: ¿handlers centralizados o try/catch repetido por endpoint? Contar
   bloques por archivo. ¿El mismo error mapea a códigos distintos en sitios distintos?
7. Adaptadores restantes (storage, ai, email, logging, métricas, colas): ¿todos detrás de
   puerto? ¿Cuál es el huérfano?
8. Inyección de dependencias: ¿contenedor, factories, construcción inline repetida?

## Capa UI / PRESENTATION (frontend: components, pages, views, hooks/composables)

1. ¿Hay reglas de negocio dentro de componentes (cálculos de precios, elegibilidad,
   validaciones semánticas)? Deberían vivir en el dominio/servicios — el componente presenta.
2. ¿Los componentes llaman al cliente HTTP/SDK directamente o pasan por una capa de
   servicios/repositorios de datos? Contar componentes con fetch/axios/cliente inline.
3. Container-presentational (o equivalente): ¿los componentes de presentación reciben datos
   por props/inputs o cada uno busca los suyos? ¿Hay patrón o cada página es un mundo?
4. Estado global: ¿store con dominios separados o god-store que todos mutan? ¿Quién puede
   escribir cada slice? ¿Estado del servidor cacheado (query lib) mezclado con estado de UI?
5. ¿Los tipos del API response se usan crudos en toda la UI o se mapean a view models donde
   difieren? (si el backend renombra un campo, ¿cuántos archivos se tocan?)
6. Duplicación de validaciones: ¿el mismo esquema compartido (Zod/Yup) o reglas re-escritas
   a mano en cada form?
7. ¿Hay componentes de `shared/ui` importando de features concretas? (inversión de la
   dirección: lo genérico no conoce lo específico)

## Módulos / Features (feature-sliced, modular monolith)

1. ¿Cada módulo expone un API público (index/exports/`__init__`) o los vecinos importan
   de sus archivos internos? Contar imports profundos entre módulos hermanos.
2. ¿Hay dos módulos escribiendo las mismas tablas / el mismo slice de store sin contrato?
   Mapear tabla→módulos que la tocan.
3. ¿Existen ciclos entre módulos? (A importa de B y B de A, directo o transitivo)
4. ¿`shared/` es realmente compartido-genérico o es el cajón donde se esconde lógica de
   negocio que nadie quiso ubicar?
5. Tamaños relativos: ¿hay un módulo-dios que concentra la mitad del sistema?

## Capas transversales (core, shared, common, utils, lib)

1. ¿Qué contienen exactamente? ¿Config, helpers, lógica de negocio disfrazada de util?
2. ¿Quién los importa? (domain importando shared técnico es sospechoso)
3. ¿Hay lógica de negocio (reglas, niveles, normalizaciones semánticas) que pertenece a domain?
