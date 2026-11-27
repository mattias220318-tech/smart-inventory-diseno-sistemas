# ADR-004 — Reserva síncrona Fulfillment → Inventario; FEFO vive en Inventario

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HU-08, HU-09 |
| Diagramas afectados | flujo-c-secuencia, flujo-c-actividad, c4-componentes-inventario, c4-componentes-fulfillment |

## Contexto

Fulfillment necesita saber si hay stock antes de crear la tarea de preparación. Además, dos pedidos pueden pedir el mismo lote a la vez. Había que decidir quién es dueño de la reserva y si la interacción es síncrona o por hechos.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. Fulfillment guarda las reservas y elige los lotes | Fulfillment no depende de Inventario para reservar | Dos escritores del stock disponible; doble asignación posible |
| B. Reserva asíncrona por hechos (Fulfillment pide, Inventario responde con un hecho) | Desacoplado | El pedido no sabe en el momento si hay stock; flujo más complejo de seguir |
| C. Reserva síncrona; Inventario es dueño de la reserva y aplica FEFO | Respuesta inmediata; un solo escritor del disponible | Fulfillment depende de que Inventario responda |

## Decisión

Opción C. Fulfillment solicita la reserva a Inventario y espera la respuesta (confirmada, parcial o rechazada). Inventario selecciona lotes con FEFO, crea la reserva y descuenta el disponible en una sola transacción local, atendiendo una a la vez las reservas que compiten por el mismo lote.

## Consecuencias

- **Positivas:** 0 sobre-asignaciones (QS-CON-01); la regla FEFO está en un solo lugar; Fulfillment decide con información cierta.
- **Negativas:** si Inventario no está disponible, no se pueden reservar pedidos; la reserva debe responder en menos de 800 ms en el p95 (QS-REN-02); el acceso serializado por lote puede volverse cuello de botella en picos.
