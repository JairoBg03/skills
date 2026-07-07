---
name: web-systems
description: >
  Construye sistemas web completos y personalizados tipo marketplace, delivery (Rappi),
  ride-hailing (Uber), catálogo/streaming (Netflix), reservas o SaaS — desde el modelado
  de datos hasta backend y frontend — sobre una base arquitectónica extensible
  (monolito modular + screaming architecture + puertos/adapters).
  Stack: Next.js + TypeScript + PostgreSQL + Drizzle + Better Auth + Tailwind/shadcn.
  Trigger: cuando el usuario pida crear un sistema web, plataforma, marketplace,
  app tipo Uber/Rappi/Netflix/Airbnb, delivery, catálogo, sistema de reservas,
  e-commerce multi-vendor, SaaS, "sistema de pedidos", "plataforma web completa".
license: Apache-2.0
metadata:
  author: gentleman-programming
  version: "1.0"
---

## Cuándo usar

- El usuario quiere un sistema web completo con base de datos, backend y frontend
- Pide una app "tipo Uber / Rappi / Netflix / Airbnb / Mercado Libre"
- Necesita una base sólida para construir encima: auth, roles, módulos de negocio, pagos, tiempo real
- Está en fase de discovery: qué entidades, qué flujos, qué módulos

NO usar para: landing pages o sitios de marketing (→ skill `landing-pages`).

## Stack (y por qué)

| Pieza | Elección | Por qué | Alternativa descartada |
|-------|----------|---------|------------------------|
| Base | **Next.js 15 (App Router) + TypeScript** | Full-stack en un solo deploy; server actions + route handlers; un solo lenguaje en todo el sistema | SPA + API separada (más piezas para mantener; se migra a eso solo cuando llega app móvil o equipo backend dedicado) |
| Base de datos | **PostgreSQL** | Transacciones reales (pedidos/pagos), PostGIS (geolocalización), JSONB (catálogos flexibles), full-text search — un solo motor cubre los 5 tipos de sistema | MongoDB (integridad relacional débil para dinero y pedidos), una DB por servicio (microservicios prematuros) |
| ORM | **Drizzle** | SQL-first, migraciones legibles, inferencia TS, liviano en serverless | Prisma (válida, pero más magia y peor arranque en frío) |
| Auth | **Better Auth** | Self-hosted (sin lock-in), plugins de organizaciones/roles/admin, TS nativo | Clerk/Auth0 (SaaS de pago, lock-in), NextAuth (RBAC pobre) |
| UI | **Tailwind v4 + shadcn/ui** | Componentes que se COPIAN al repo y se personalizan con tokens propios — no son dependencia | MUI/Ant Design (theming rígido, look de plantilla difícil de escapar) |
| Validación | **Zod** | Un solo contrato compartido: formularios, server actions, API, env |
| Tiempo real | **Puerto `RealtimePort`** → Supabase Realtime (serverless) o socket.io (servidor propio) | La elección depende del hosting; el dominio no se entera | — |
| Pagos | **Puerto `PaymentPort`** → Stripe / MercadoPago / Culqi | Global vs LatAm vs Perú — se cambia de pasarela sin tocar el negocio | — |
| Storage | **S3-compatible (Cloudflare R2)** | Barato, sin costo de egreso, presigned URLs | Guardar archivos en el servidor (se pierde al redeploy) |
| Deploy | **Vercel + Neon/Supabase** (rápido) o **Railway / VPS + Docker** (todo junto) | Ver [references/infra-deploy.md](references/infra-deploy.md) | Kubernetes (no a este tamaño) |

**Nota**: en la skill `landing-pages` los UI kits están prohibidos porque ahí el producto ES la identidad visual. En un sistema, el producto es el FLUJO — shadcn se personaliza con tokens y acelera meses. Contexto distinto, regla distinta.

## Decisión arquitectónica central: monolito modular

NO microservicios. Estos sistemas son 90% CRUD + auth + roles + estados + algo de tiempo real; los microservicios a este tamaño solo agregan red, latencia y deploys que coordinar. La base es un **monolito modular con screaming architecture**: se abre `src/modules/` y se lee QUÉ hace el negocio, no qué framework usa.

```
src/
├── modules/                  # un módulo = una capacidad de negocio
│   └── orders/
│       ├── domain/           # entidades, reglas, máquinas de estado — TS puro, CERO imports de framework
│       ├── application/      # casos de uso (place-order.ts) — reciben puertos, no saben de HTTP
│       ├── infrastructure/   # repositorios Drizzle, adapters
│       └── ui/               # componentes React del módulo
├── shared/
│   ├── db/                   # schema Drizzle, cliente, migraciones
│   ├── ports/                # PaymentPort, RealtimePort, StoragePort, NotificationPort
│   ├── adapters/             # stripe.ts, mercadopago.ts, supabase-realtime.ts, r2.ts
│   └── ui/                   # design system compartido (atomic)
└── app/                      # rutas Next — SOLO orquestación: authz + validar + llamar caso de uso
```

Regla de dependencia (se audita, no se negocia): `domain` no importa de nadie. `application` importa domain y puertos. `infrastructure` implementa. `app/` y `ui/` son cáscara. Detalle completo en [references/architecture.md](references/architecture.md).

## Tipo de sistema → módulos base

| Sistema | Módulos | Punto crítico |
|---------|---------|---------------|
| Delivery (Rappi) | identity, catalog, cart, orders, courier, tracking, payments, notifications | Máquina de estados del pedido + snapshot de precios |
| Ride-hailing (Uber) | identity, trips, matching, tracking, payments, ratings | Matching geoespacial (PostGIS) + tarifas snapshot |
| Catálogo/streaming (Netflix) | identity, catalog, search, profiles, subscriptions, playback | Full-text search + webhooks de suscripción; el video NUNCA se hostea propio |
| Reservas (Airbnb/citas) | identity, resources, availability, bookings, payments | Doble reserva imposible A NIVEL DE DB (constraint EXCLUDE) |
| Marketplace multi-vendor | identity, vendors, catalog, orders, payouts, reviews | Saldos como ledger append-only, nunca columna `balance` |

Recetas de dominio por sistema (entidades, estados, gotchas): [references/domain-recipes.md](references/domain-recipes.md).

## Flujo de trabajo (obligatorio, en orden)

1. **Discovery** — completa [assets/discovery-template.md](assets/discovery-template.md) CON el usuario. Sin actores, flujo crítico y modelo de negocio claros, NO se modela nada.
2. **Modelado de datos PRIMERO** — schema Drizzle completo + máquinas de estado de las entidades con ciclo de vida. El schema es el contrato del sistema.
3. **Esqueleto** — proyecto base: auth + RBAC + layout + módulo identity + tokens de diseño.
4. **Módulos por prioridad de negocio** — vertical slices: cada módulo COMPLETO (domain → infra → ui) antes de empezar el siguiente. El flujo que genera dinero va primero.
5. **Integraciones vía puertos** — pagos, realtime, storage, notificaciones. Copiar anatomía de [assets/module-blueprint.md](assets/module-blueprint.md).
6. **Hardening + deploy** — checklist de abajo, seeds, backups. Guía: [references/infra-deploy.md](references/infra-deploy.md).

## Patrones críticos

- **Authz en CADA mutación**: server action y route handler empiezan con `requireUser()`/`requireRole()`. El middleware NO basta.
- **Validación server-side siempre**: todo input pasa por Zod en el servidor, aunque el form ya valide.
- **Dinero en centavos (integer)**: nunca float, nunca decimal en JS. El monto lo calcula el SERVIDOR, jamás llega del cliente.
- **Estados = máquina explícita**: transiciones válidas en un mapa en `domain/`, con función `canTransition()`. Nada de `UPDATE status` libre.
- **Snapshot de precios**: `order_items` guarda el precio al momento de la compra. El catálogo cambia; el pedido, no.
- **Webhooks firmados e idempotentes**: verificar firma + constraint UNIQUE sobre el id del evento externo.
- **Transacciones** en toda operación multi-tabla (pedido + items + pago).
- **Soft delete + auditoría** en entidades de negocio (`deleted_at`, `created_by`).

## Checklist antes de entregar

- [ ] Cada server action/route handler: authz → Zod → caso de uso (en ese orden)
- [ ] Índices en todas las FKs y campos de búsqueda/filtrado
- [ ] Máquinas de estado cubiertas con tests (transiciones inválidas rechazadas)
- [ ] Webhooks: firma verificada + reintento idempotente probado
- [ ] Rate limiting en endpoints públicos (login, registro, webhooks)
- [ ] Variables de entorno validadas con Zod al arrancar
- [ ] Seeds de datos demo funcionando (`pnpm db:seed`)
- [ ] Backups automáticos configurados en el proveedor
- [ ] Panel admin: el dueño puede operar su día a día sin tocar la DB

## Comandos

```bash
# Crear proyecto
pnpm create next-app@latest mi-sistema --typescript --tailwind --app --src-dir
cd mi-sistema
pnpm add drizzle-orm postgres zod better-auth
pnpm add -D drizzle-kit
pnpm dlx shadcn@latest init

# Base de datos local + migraciones
docker compose up -d                 # Postgres local (compose en infra-deploy.md)
pnpm drizzle-kit generate            # genera migración desde el schema
pnpm drizzle-kit migrate             # aplica

# Desarrollo
pnpm dev
pnpm build
```

## Recursos

- **Templates**: [assets/discovery-template.md](assets/discovery-template.md) — cuestionario de discovery; [assets/module-blueprint.md](assets/module-blueprint.md) — anatomía de un módulo lista para copiar
- **Guías**: [references/architecture.md](references/architecture.md) — arquitectura, puertos, RBAC, camino a app móvil; [references/domain-recipes.md](references/domain-recipes.md) — recetas por tipo de sistema; [references/infra-deploy.md](references/infra-deploy.md) — hosting, pagos, realtime, backups
