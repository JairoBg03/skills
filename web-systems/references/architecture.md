# Arquitectura — monolito modular con puertos

La base de TODOS los sistemas es la misma cáscara; lo que cambia son los módulos.
Esto es lo que permite vender "personalizado" sin empezar de cero cada vez.

## Regla de dependencia

```
app/ ──▶ modules/*/application ──▶ modules/*/domain
              │
              └──▶ shared/ports  ◀── shared/adapters (implementan)
```

- `domain/`: TS puro. Cero imports de Next, React, Drizzle o librerías de infraestructura. Aquí viven entidades, reglas y máquinas de estado. Si no compila fuera de Next, está mal.
- `application/`: casos de uso. Reciben repositorios y puertos como dependencias (inyección por parámetro, sin contenedor DI — no hace falta a este tamaño).
- `infrastructure/`: repositorios Drizzle y cualquier detalle técnico del módulo.
- `ui/`: componentes React del módulo (container-presentational: el container llama actions, los presentational reciben props).
- `app/`: rutas. Un route handler o server action tiene EXACTAMENTE tres líneas de responsabilidad: authz → validación Zod → llamar al caso de uso. Si hay un `if` de negocio en `app/`, está en el lugar equivocado.

## Anatomía de un server action (el patrón que se repite en todo el sistema)

```ts
"use server";
import { requireUser } from "@/shared/auth";
import { placeOrderSchema } from "@/modules/orders/domain/schemas";
import { placeOrder } from "@/modules/orders/application/place-order";
import { buildOrderDeps } from "@/modules/orders/infrastructure/deps";

export async function placeOrderAction(raw: unknown) {
  const session = await requireUser();               // 1. authz — SIEMPRE primero
  const input = placeOrderSchema.parse(raw);          // 2. validación server-side
  return placeOrder(                                  // 3. caso de uso
    { ...input, customerId: session.user.id },
    buildOrderDeps(),
  );
}
```

Nunca: lógica de precios, estados o permisos dentro de la action. La action es cáscara.

## Puertos (shared/ports/)

Un puerto por servicio externo. El dominio habla con la interfaz; el adapter concreto se elige por configuración.

```ts
// shared/ports/payment-port.ts
export interface PaymentPort {
  createCharge(params: {
    amountCents: number;          // SIEMPRE centavos
    currency: string;
    customerRef: string;
    idempotencyKey: string;       // el mismo pedido nunca cobra dos veces
  }): Promise<{ chargeId: string; status: "succeeded" | "pending" | "failed" }>;
  verifyWebhook(payload: string, signature: string): PaymentEvent;
}
```

Catálogo de puertos base:

| Puerto | Adapters típicos |
|--------|------------------|
| `PaymentPort` | stripe, mercadopago, culqi |
| `RealtimePort` | supabase-realtime, socket.io |
| `StoragePort` | r2, s3, local (dev) |
| `NotificationPort` | resend (email), twilio/whatsapp, push |

Beneficio directo: cambiar de pasarela de pago para otro cliente/país = escribir un adapter. El resto del sistema no se toca.

## Auth y RBAC

- Better Auth con plugin de roles. Roles según el sistema: `admin` + los actores del discovery (`customer`, `courier`, `vendor`…).
- Helpers únicos en `shared/auth.ts`: `requireUser()`, `requireRole("admin")`. Toda mutación los usa. Prohibido chequear roles ad-hoc en componentes.
- La UI esconde botones por rol (UX); el SERVIDOR es quien niega (seguridad). Las dos capas, siempre.
- Ownership: no basta con el rol — el repartidor solo ve SUS entregas. El caso de uso valida pertenencia (`order.courierId === session.user.id`), no la query del frontend.

## Multi-tenancy

- Venta típica (un sistema para UN negocio): single-tenant. No agregar `tenant_id` "por si acaso".
- Solo si el producto es SaaS (muchos negocios en la misma instancia): columna `organization_id` en cada tabla de negocio + plugin organizations de Better Auth + filtro obligatorio en repositorios.

## Camino a app móvil (la pregunta llega siempre)

La arquitectura ya lo resuelve: los casos de uso no saben de HTTP.

1. Crear `app/api/v1/` con route handlers que llaman a los MISMOS casos de uso con los MISMOS schemas Zod.
2. Auth por bearer token (Better Auth lo soporta).
3. La app (Expo/React Native) consume esa API.

No se reescribe backend; se agrega una puerta de entrada. Por esto los `if` de negocio no viven en server actions.

## Cuándo SÍ separar servicios

Señales reales (no modas): procesamiento pesado de media, jobs que tumban el proceso web, equipos separados con deploys que chocan. La extracción es por MÓDULO (el módulo ya tiene sus fronteras), no un rewrite. Hasta entonces: un deploy, una DB, cero red interna.
