# Infraestructura y deploy

La decisión de hosting se toma en discovery (presupuesto + tiempo real + jobs), no al final.

## Decisión de hosting

| Opción | Cuándo | Tradeoff |
|--------|--------|----------|
| **Vercel + Neon/Supabase** | MVP rápido, tráfico variable, sin jobs pesados | El más simple de operar. Sin procesos persistentes: websockets propios y BullMQ NO — realtime vía Supabase, jobs vía cron/QStash |
| **Railway / Render** | Necesitas socket.io, BullMQ, o todo en un solo lugar | Servidor persistente con precio predecible; deploy casi tan simple (conectar repo) |
| **VPS + Docker + Coolify/Dokploy** | Presupuesto ajustado a escala, varios sistemas de clientes en una máquina | El más barato por recurso; requiere encargarse de updates y monitoreo |

Regla práctica: catálogos y reservas → Vercel + Neon. Delivery/ride-hailing con tracking en vivo → Railway o VPS (socket.io) o Vercel + Supabase Realtime.

## PostgreSQL gestionado

- **Neon**: serverless, branching de DB (una rama por PR), buen free tier.
- **Supabase**: Postgres + Realtime + Storage en uno. Se usa como INFRAESTRUCTURA (DB/realtime vía puertos) — la auth sigue siendo Better Auth para no casarse con el proveedor.
- PostGIS disponible en ambos (`CREATE EXTENSION postgis`).

## Local: docker-compose

```yaml
services:
  db:
    image: postgis/postgis:16-3.4
    environment:
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: app
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]
  redis:            # solo si hay jobs/colas
    image: redis:7-alpine
    ports: ["6379:6379"]
volumes:
  pgdata:
```

## Pagos

| Pasarela | Cuándo |
|----------|--------|
| **Stripe** | Global, mejor DX, suscripciones y split (Connect) maduros |
| **MercadoPago** | LatAm: métodos locales, cuotas, efectivo (además de tarjeta) |
| **Culqi** | Perú: tarjetas locales, Yape/PagoEfectivo |

Reglas no negociables, independientes de la pasarela:

1. El monto lo calcula el servidor desde la DB — el payload del cliente solo dice QUÉ compra, jamás CUÁNTO cuesta.
2. Webhook con firma verificada; sin firma válida → 400 y log.
3. Idempotencia en ambos sentidos: `idempotencyKey` al cobrar, UNIQUE del event id al recibir.
4. El estado "pagado" lo dicta el webhook, no el redirect de vuelta al sitio (el usuario puede cerrar la pestaña).

## Tiempo real

- **Supabase Realtime** (adapter serverless): canales por entidad (`order:{id}`), el server publica en las transiciones de estado.
- **socket.io** (adapter con servidor propio): rooms por pedido/viaje; requiere Railway/VPS.
- Antipatrón: streaming de posición GPS a la DB. La posición viva viaja por el canal; la DB guarda hitos.

## Storage, email y jobs

- **Archivos**: Cloudflare R2 (S3-compatible, sin costo de egreso). Subida directa del navegador con presigned URLs — los archivos no pasan por el servidor.
- **Email transaccional**: Resend + react-email (plantillas en JSX, versionadas en el repo).
- **Jobs/colas**: BullMQ + Redis si hay servidor persistente (asignación de repartidores, payouts, recordatorios). En Vercel: Vercel Cron para programados y QStash para encolar.

## Configuración y seguridad operativa

- **Env validado al boot** con Zod (`shared/env.ts`): la app no arranca con configuración incompleta — falla en deploy, no en runtime frente al usuario.
- **Rate limiting** en login, registro y endpoints públicos (Upstash Ratelimit en serverless; middleware propio en servidor persistente).
- **Backups**: activar PITR/backup diario del proveedor + `pg_dump` semanal fuera del proveedor. Probar UNA restauración antes de lanzar — backup no probado no es backup.
- **Migraciones en CI/CD**: `drizzle-kit migrate` como paso de deploy, nunca a mano en producción.
- **Observabilidad mínima**: Sentry (errores) + logs estructurados del proveedor. Sin esto, el primer bug en producción se debuggea a ciegas.

## Checklist de salida a producción

- [ ] Migraciones aplicadas por pipeline, no a mano
- [ ] Webhooks apuntando al dominio final y verificados con evento de prueba
- [ ] Backup restaurado una vez con éxito
- [ ] Rate limiting activo en auth y endpoints públicos
- [ ] Sentry recibiendo errores de front y server
- [ ] Dominio + SSL + www→apex resuelto
- [ ] Panel admin accesible solo con rol admin (probado con usuario normal)
