# Matriz de interacciones entre componentes

| Campo | Valor |
|---|---|
| Historia | HA-12 |
| Rol responsable | José Rosero, revisada contra el C4 por Sebastián Granja |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

28 interacciones a nivel **conceptual**: quién, a quién, para qué, si la respuesta es inmediata o eventual y qué pasa si falla. Cada fila corresponde a una flecha del [C4 nivel 2](../diagramas/c4-contenedores.svg) y a un paso de un flujo ([flujos.md](../arquitectura/flujos.md)). No se especifican endpoints, métodos, colas ni formatos de mensaje (fuera de alcance).

Tipo: **C** = comando (pide un cambio) · **Q** = consulta · **H** = notificación de un hecho de negocio.

## Flujo A — Recepción

| ID | Paso | Origen | Destino | Propósito de negocio | Tipo | Respuesta | Si el destino no responde | Efecto en el flujo | Dato (dueño) | ADR |
|---|---|---|---|---|---|---|---|---|---|---|
| I-01 | A1 | Capa de aplicación | Inventario | Registrar una recepción | C | Inmediata | Se informa al operador; reintenta con el mismo identificador sin duplicar | Sin recepción no cambia el saldo | Movimiento, saldo (Inventario) | ADR-003 |
| I-02 | A3 | Inventario | Catálogo | Validar SKU y ubicación | Q | Inmediata | La recepción no se registra; se informa "catálogo no disponible" | Evita saldos de SKU inexistentes | SKU, ubicación (Catálogo) | ADR-002 |
| I-03 | A7 | Inventario | Broker | Publicar "Recepción registrada" y "Saldo cambiado" | H | Eventual | El hecho queda en el Outbox y se publica al recuperarse | Dispara proyección, Lakehouse y Flujo B | Hecho (Inventario) | ADR-003, ADR-008 |
| I-04 | A8 | Broker | Proyección de lectura | Actualizar stock e indicadores | H | Eventual | La vista queda atrasada y muestra su antigüedad | Dashboard actualizado (< 5 s en el 95 %) | Copia de saldo | ADR-005 |
| I-05 | A8 | Broker | Lakehouse | Guardar el histórico | H | Eventual | El broker retiene el hecho; se procesa después | Analítica completa | Copia histórica | ADR-003 |
| I-06 | A8 / B1 | Broker | Reposición | Avisar el cambio de saldo | H | Eventual | Se procesa al recuperarse; las alertas se retrasan | Inicia el Flujo B | Saldo (Inventario) | ADR-003 |

## Flujo B — Reposición

| ID | Paso | Origen | Destino | Propósito de negocio | Tipo | Respuesta | Si el destino no responde | Efecto en el flujo | Dato (dueño) | ADR |
|---|---|---|---|---|---|---|---|---|---|---|
| I-07 | B4 | Reposición | Broker | Publicar alerta y sugerencia | H | Eventual | Queda en el Outbox de Reposición | El planificador ve la alerta | Alerta, sugerencia (Reposición) | ADR-003 |
| I-08 | B5 | Broker | Proyección de lectura | Mostrar alertas y sugerencias | H | Eventual | La vista queda atrasada con aviso | Alerta visible en el dashboard | Copia de alerta | ADR-005 |
| I-09 | B6 | Capa de aplicación | Proyección de lectura | Leer el detalle de la sugerencia | Q | Inmediata | Se muestra la última vista con aviso | El planificador revisa antes de decidir | Copia de sugerencia | ADR-005 |
| I-10 | B6 | Capa de aplicación | Reposición | Aprobar o rechazar la sugerencia | C | Inmediata | No se aprueba nada; se informa al usuario | Decide la compra | Sugerencia (Reposición) | ADR-002 |
| I-11 | B8 | Reposición | Inventario | Leer el disponible autorizado antes de crear la orden | Q | Inmediata | La aprobación queda pendiente; nunca se usa el dato de la proyección | Cantidad correcta en la orden | Saldo (Inventario) | ADR-005 |
| I-12 | B9 | Reposición | Broker | Publicar "Orden de compra creada" | H | Eventual | Queda en el Outbox | Dashboard muestra la orden | Orden de compra (Reposición) | ADR-003 |
| I-13 | B10 | Broker | Proyección de lectura | Mostrar el estado de compras | H | Eventual | La vista queda atrasada con aviso | Navegación al detalle | Copia de orden | ADR-005 |

## Flujo C — Reserva, FEFO y despacho

| ID | Paso | Origen | Destino | Propósito de negocio | Tipo | Respuesta | Si el destino no responde | Efecto en el flujo | Dato (dueño) | ADR |
|---|---|---|---|---|---|---|---|---|---|---|
| I-14 | C1 | Capa de aplicación | Fulfillment | Confirmar el pedido para preparación | C | Inmediata | Se informa al coordinador | Inicia el Flujo C | Pedido (Fulfillment) | ADR-002 |
| I-15 | C2 | Fulfillment | Inventario | Solicitar la reserva FEFO | C | Inmediata | El pedido queda Creado y se reintenta | Confirmada, parcial o rechazada | Reserva (Inventario) | ADR-004 |
| I-16 | C6 | Inventario | Broker | Publicar "Stock reservado" | H | Eventual | Queda en el Outbox | Dashboard muestra reservado | Reserva (Inventario) | ADR-003 |
| I-17 | C8 | Capa de aplicación | Fulfillment | Confirmar el picking | C | Inmediata | Se informa al preparador; reintenta | Pedido Preparado | Tarea (Fulfillment) | ADR-002 |
| I-18 | C9 | Fulfillment | Inventario | Consumir la reserva y registrar la salida | C | Inmediata | La tarea queda pendiente de cierre; reintento idempotente | Saldo físico baja | Reserva, movimiento (Inventario) | ADR-004 |
| I-19 | C10 | Fulfillment | Flota | Solicitar el despacho | C | Inmediata | Circuit Breaker; el pedido queda en "Despacho solicitado" | Asigna transporte | Solicitud (Fulfillment) → asignación (Flota) | ADR-006 |
| I-20 | C11 | Flota | Transportistas | Solicitar una recogida | C | Inmediata | Circuit Breaker en el adaptador; reintento idempotente | Camión asignado | Ruta, camión (Flota) | ADR-006 |
| I-21 | C11 | Flota | Plataforma AMR | Asignar una tarea a un AMR | C | Inmediata | Se usa otro AMR o la solicitud queda en cola | AMR asignado | AMR (Flota) | ADR-006 |
| I-22 | C12 | Flota | Broker | Publicar despacho asignado, progreso, completado y posición agregada | H | Eventual | Flota conserva los hechos y los publica al recuperarse | Dashboard y Fulfillment se enteran | Ruta, AMR (Flota) | ADR-008 |
| I-23 | C13 | Broker | Fulfillment | Avisar "Despacho completado" | H | Eventual | El pedido sigue en "Despacho solicitado" hasta recibirlo | Pedido Despachado | Pedido (Fulfillment) | ADR-003 |
| I-24 | C13 | Fulfillment | Broker | Publicar "Pedido despachado" | H | Eventual | Queda en el Outbox de Fulfillment | Flujo de pedidos actualizado | Pedido (Fulfillment) | ADR-003 |

## Telemetría (HU-11), dashboard y seguridad

| ID | Paso | Origen | Destino | Propósito de negocio | Tipo | Respuesta | Si el destino no responde | Efecto en el flujo | Dato (dueño) | ADR |
|---|---|---|---|---|---|---|---|---|---|---|
| I-25 | T1 | Plataforma AMR / Transportistas | Gateway de telemetría | Reportar posición y estado | H | Eventual | Se usa la última posición conocida; "sin señal" tras 30 s | Mapa de planta actualizado | Telemetría (Flota) | ADR-008 |
| I-26 | T2 | Gateway de telemetría | Flota | Entregar telemetría normalizada | H | Eventual | El gateway retiene los reportes; Flota escala consumidores | Progreso de despacho | Telemetría (Flota) | ADR-001 |
| I-27 | D1 | Capa de aplicación | Proyección de lectura | Leer indicadores y plantas | Q | Inmediata | Se muestra la última vista con aviso de antigüedad | Dashboard disponible aunque caiga un servicio | Copias | ADR-005 |
| I-28 | S1 | Capa de aplicación | Proveedor de identidad | Verificar identidad y rol del usuario | Q | Inmediata | No se permite ninguna acción; solo lectura cacheada | Protege operaciones sensibles | Identidad (externo) | ADR-002 |

## Versión visual

![Interacciones numeradas](../diagramas/interacciones-componentes.svg)

## Verificación

- [x] 28 interacciones (rango pedido: 20 a 30).
- [x] Cubren los flujos A, B y C, la telemetría y el dashboard.
- [x] Cada fila corresponde a una flecha del C4 nivel 2 y a un paso de un flujo; ninguna interacción huérfana.
- [x] Ninguna interacción escribe datos de otra capacidad.
- [x] Sin endpoints, métodos HTTP, colas ni formatos de mensaje.

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 1.0 | 2026-11-27 | 28 interacciones y diagrama numerado | HA-12 |
