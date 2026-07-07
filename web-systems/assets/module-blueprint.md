# Blueprint de módulo

Anatomía completa de un módulo usando `orders` (delivery) como ejemplo.
Copiar la estructura para CADA módulo nuevo; cambiar dominio, no forma.

```
src/modules/orders/
├── domain/
│   ├── order.ts              # tipos y reglas puras
│   ├── order-status.ts       # máquina de estados
│   └── schemas.ts            # Zod compartido (form + action + API)
├── application/
│   ├── place-order.ts        # casos de uso — reciben deps, no saben de HTTP
│   └── update-order-status.ts
├── infrastructure/
│   ├── order-repository.ts   # Drizzle
│   └── deps.ts               # arma las dependencias concretas
└── ui/
    ├── order-summary.tsx
    └── order-tracker.tsx
```

## domain/order-status.ts — la máquina de estados

```ts
export const ORDER_TRANSITIONS = {
  pending: ["confirmed", "cancelled"],
  confirmed: ["preparing", "cancelled"],
  preparing: ["ready"],
  ready: ["picked_up"],
  picked_up: ["delivered"],
  delivered: [],
  cancelled: [],
} as const;

export type OrderStatus = keyof typeof ORDER_TRANSITIONS;

export function canTransition(from: OrderStatus, to: OrderStatus): boolean {
  return (ORDER_TRANSITIONS[from] as readonly string[]).includes(to);
}
```

TS puro: se testea sin levantar nada, y el diagrama de estados ES el código.

## domain/schemas.ts — un contrato, tres consumidores

```ts
import { z } from "zod";

export const placeOrderSchema = z.object({
  storeId: z.string().uuid(),
  items: z.array(z.object({
    productId: z.string().uuid(),
    quantity: z.number().int().min(1).max(50),
  })).min(1),
  deliveryAddressId: z.string().uuid(),
  // NOTA: sin precios. El monto lo calcula el servidor desde la DB.
});

export type PlaceOrderInput = z.infer<typeof placeOrderSchema> & {
  customerId: string; // lo inyecta la action desde la sesión, nunca el cliente
};
```

## application/place-order.ts — el caso de uso

```ts
import type { OrderRepository } from "../infrastructure/order-repository";
import type { PaymentPort } from "@/shared/ports/payment-port";
import type { RealtimePort } from "@/shared/ports/realtime-port";
import type { PlaceOrderInput } from "../domain/schemas";

type Deps = { orders: OrderRepository; payments: PaymentPort; realtime: RealtimePort };

export async function placeOrder(input: PlaceOrderInput, deps: Deps) {
  // 1. Precios REALES desde la DB — snapshot al pedido
  const priced = await deps.orders.priceItems(input.storeId, input.items);

  // 2. Transacción: pedido + items + intento de cobro nacen juntos
  const order = await deps.orders.createWithItems({
    customerId: input.customerId,
    storeId: input.storeId,
    items: priced,                 // incluye unit_price_cents congelado
    totalCents: priced.reduce((s, i) => s + i.unitPriceCents * i.quantity, 0),
    status: "pending",
  });

  // 3. Cobro idempotente: reintento del cliente ≠ doble cobro
  const charge = await deps.payments.createCharge({
    amountCents: order.totalCents,
    currency: order.currency,
    customerRef: input.customerId,
    idempotencyKey: `order:${order.id}`,
  });

  // 4. Notificar por canal del pedido
  await deps.realtime.publish(`order:${order.id}`, { type: "created", status: order.status });

  return { orderId: order.id, chargeStatus: charge.status };
}
```

## infrastructure/order-repository.ts — transición de estado segura

```ts
// Valida la transición DENTRO de la misma query — sin ventana de carrera
export async function transitionStatus(orderId: string, from: OrderStatus, to: OrderStatus) {
  if (!canTransition(from, to)) throw new InvalidTransitionError(from, to);

  const updated = await db
    .update(orders)
    .set({ status: to, updatedAt: sql`now()` })
    .where(and(eq(orders.id, orderId), eq(orders.status, from)))  // ← guard en el WHERE
    .returning();

  if (updated.length === 0) throw new StaleStatusError(orderId); // otro proceso ganó
  return updated[0];
}
```

## La cáscara en app/ — siempre las mismas tres líneas

```ts
"use server";
export async function placeOrderAction(raw: unknown) {
  const session = await requireUser();                        // 1. authz
  const input = placeOrderSchema.parse(raw);                   // 2. validación
  return placeOrder({ ...input, customerId: session.user.id }, buildOrderDeps()); // 3. caso de uso
}
```

Cuando llegue la app móvil, `app/api/v1/orders/route.ts` repite estas mismas tres líneas
con bearer token en lugar de cookie — el caso de uso ni se entera.
