# Diagramas de estado

| Campo | Valor |
|---|---|
| Historia | HA-10 |
| Rol responsable | Ramsés Díaz (Scrum Master) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Estas transiciones son las que protege el **patrón State** ([informe de patrones](../patrones/informe.md), P4): cualquier transición que no esté en estas tablas se rechaza, y solo la capacidad dueña cambia el estado.

## 1. Pedido — dueño: Fulfillment

![Estados del pedido](../diagramas/estados-pedido.svg)

| Transición | Evento | Guarda | Dueño |
|---|---|---|---|
| — → Creado | Pedido registrado | — | Fulfillment |
| Creado → Reservado | Reserva confirmada por Inventario | Stock elegible suficiente | Fulfillment |
| Creado → Reserva parcial | Reserva parcial | El pedido admite parcial | Fulfillment |
| Creado → En espera de stock | Reserva rechazada | Sin stock elegible | Fulfillment |
| En espera de stock → Creado | Entra stock | Se reintenta la reserva | Fulfillment |
| Reserva parcial → Reservado | Se completa la reserva | — | Fulfillment |
| Reserva parcial → En preparación | Coordinador acepta despachar parcial | — | Fulfillment |
| Reservado → En preparación | Tarea de preparación creada | — | Fulfillment |
| En preparación → Preparado | Picking confirmado | Reserva consumida en Inventario | Fulfillment |
| Preparado → Despacho solicitado | Solicitud a Flota | — | Fulfillment |
| Despacho solicitado → Despachado | Hecho "Despacho completado" de Flota | — | Fulfillment |
| Despachado → Entregado | Entrega confirmada | — | Fulfillment |
| Creado, Reservado, Reserva parcial, En espera → Cancelado | Cancelación | Si hay reserva, se libera | Fulfillment |

## 2. Reserva — dueño: Inventario

![Estados de la reserva](../diagramas/estados-reserva.svg)

| Transición | Evento | Guarda | Dueño |
|---|---|---|---|
| — → Solicitada | Fulfillment solicita reserva | — | Inventario |
| Solicitada → Confirmada | Lotes FEFO asignados | Stock elegible ≥ cantidad | Inventario |
| Solicitada → Confirmada parcial | Lotes FEFO asignados | 0 < stock elegible < cantidad y admite parcial | Inventario |
| Solicitada → Rechazada | — | Sin stock elegible o no admite parcial | Inventario |
| Confirmada parcial → Confirmada | Entra stock | Alcanza la cantidad | Inventario |
| Confirmada / parcial → Consumida | Picking confirmado | Salida registrada en la misma transacción | Inventario |
| Confirmada / parcial → Liberada | Cancelación del pedido o 24 h sin consumir | — | Inventario |

## 3. Orden de compra — dueño: Reposición y compras

![Estados de la orden de compra](../diagramas/estados-orden-compra.svg)

| Transición | Evento | Guarda | Dueño |
|---|---|---|---|
| — → Sugerida | Alerta bajo mínimo | Sugerencia calculada | Reposición |
| Sugerida → Sugerida | Nuevo "Saldo cambiado" | Recalcula sin duplicar | Reposición |
| Sugerida → Aprobada | Aprobación | Rol y monto permitidos (R-B5, R-B6) | Reposición |
| Sugerida → Rechazada | Rechazo | Motivo obligatorio | Reposición |
| Aprobada → Emitida | Envío al proveedor | — | Reposición |
| Aprobada / Emitida → Cancelada | Cancelación o proveedor no entrega | Motivo obligatorio | Reposición |
| Emitida → Recibida parcial | Hecho "Recepción registrada" de Inventario | Cantidad recibida < pedida | Reposición |
| Emitida / Recibida parcial → Recibida | Hecho "Recepción registrada" | Cantidad completa | Reposición |

Las recepciones las registra Inventario; Reposición solo reacciona al hecho para cambiar el estado de su orden.

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 1.0 | 2026-11-27 | Estados de Pedido, Reserva y Orden de compra | HA-10 |
