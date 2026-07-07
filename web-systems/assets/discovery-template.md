# Discovery de sistema web

Completar CON el usuario antes de modelar nada. Las secciones 1–4 son obligatorias:
sin respuestas, se pregunta — no se asume. Un sistema con discovery flojo se reescribe entero a los 3 meses.

## 1. Modelo de negocio (obligatorio)

- ¿Qué se vende / se ofrece exactamente?
- ¿Quién paga y a quién? (cliente → plataforma, plataforma → vendedor/repartidor, suscripción)
- ¿Hay comisión? ¿De cuánto y sobre qué?
- ¿Cuál es el flujo que GENERA DINERO, de punta a punta? (este flujo se construye primero)

## 2. Actores y roles (obligatorio)

- Lista de actores (ej: cliente, repartidor, comercio, admin) y qué puede hacer CADA uno
- ¿Un actor puede tener varios roles? (comercio que también compra)
- ¿Qué gestiona el dueño del sistema en su día a día? (define el panel admin)

## 3. Entidades y flujo crítico (obligatorio)

- Entidades principales y sus relaciones, a mano alzada (pedido, producto, viaje, reserva…)
- Ciclo de vida de la entidad central: ¿por qué estados pasa un pedido/viaje/reserva? ¿quién dispara cada cambio?
- ¿Qué pasa cuando algo sale mal? (cancelación, reembolso, no-show, repartidor que no llega)

## 4. Tiempo real (obligatorio)

- ¿Qué necesita verse EN VIVO de verdad? (tracking del repartidor, estado del pedido, chat)
- ¿Y qué solo parece necesitarlo? (un refresh cada 30s resuelve más de lo que se cree)

## 5. Pagos

- País(es) de operación → define pasarela: Stripe (global), MercadoPago (LatAm), Culqi (Perú)
- ¿Pago único, suscripción, o split (marketplace)?
- ¿Efectivo contra entrega? (cambia el flujo de estados del pedido)

## 6. Volumen y escala honesta

- Usuarios esperados el primer año / pedidos o transacciones por día
- Esto dimensiona hosting — no se arquitecta para un millón de usuarios que no existen

## 7. Móvil

- ¿Web responsive basta para lanzar, o hay app nativa en el roadmap?
- Si hay app futura: la base ya lo soporta (casos de uso expuestos por API), pero conviene saberlo desde el día uno

## 8. Integraciones externas

- Mapas (Google Maps / Mapbox), SMS/WhatsApp, email transaccional, facturación electrónica, analytics

## 9. Restricciones

- Presupuesto mensual de infraestructura (define Vercel vs Railway vs VPS)
- Plazo y fases: ¿qué es MVP y qué es fase 2? (escribirlo evita el "ya que estamos…")
- ¿Identidad visual existente o se crea?
