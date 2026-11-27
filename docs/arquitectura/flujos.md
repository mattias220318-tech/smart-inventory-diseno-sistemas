# Fichas de los flujos de negocio

| Campo | Valor |
|---|---|
| Historias | HU-02, HU-05 a HU-11 |
| Roles responsables | Flujo A y telemetría: Ramsés Díaz · Flujo B: Briana Palacios · Flujo C: Mattias Carvajal |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 (participantes iguales al C4 nivel 2, sin escrituras cruzadas) |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Los tres flujos usan el mismo formato: diagrama de actividad con carriles, diagrama de secuencia con los participantes del C4 nivel 2 (flecha llena = síncrona, flecha abierta = hecho asíncrono, transacción local en recuadro) y esta ficha.

---

## Flujo A — Recepción y actualización de existencias

| Campo | Valor |
|---|---|
| Historias | HU-02 (apoya HU-03 y HU-12) |
| Rol responsable | Ramsés Díaz |
| Diagramas | [actividad](../diagramas/flujo-a-actividad.svg) · [secuencia](../diagramas/flujo-a-secuencia.svg) |
| ADR relacionados | ADR-002, ADR-003, ADR-005, ADR-008 |

![Flujo A — actividad](../diagramas/flujo-a-actividad.svg)

![Flujo A — secuencia](../diagramas/flujo-a-secuencia.svg)

**Disparador.** Llega mercadería y el operador de recepción registra producto, lote, cantidad, ubicación y vencimiento.

**Precondiciones.** El SKU y la ubicación existen en Catálogo; el operador tiene el rol de recepción (HU-15).

### Pasos

| # | Paso | Capacidad responsable | Tipo |
|---|---|---|---|
| 1 | El operador registra la recepción con un identificador único. | Capa de aplicación → Inventario | Comando síncrono |
| 2 | Inventario verifica que la recepción no esté ya registrada. | Inventario | Interno |
| 3 | Inventario valida SKU y ubicación, y si la categoría controla vencimiento. | Inventario → Catálogo | Consulta síncrona |
| 4 | Inventario valida que el lote no esté vencido y que la ubicación tenga espacio. | Inventario | Interno |
| 5 | En una transacción local: movimiento de entrada, saldo por lote y evento en el Outbox. | Inventario | Transacción local |
| 6 | Inventario confirma al operador. | Inventario → Capa de aplicación | Respuesta inmediata |
| 7 | El relay publica "Recepción registrada" y "Saldo cambiado". | Inventario → Broker | Hecho asíncrono |
| 8 | La proyección actualiza el dashboard; el Lakehouse guarda el histórico; Reposición evalúa el mínimo. | Proyección, Lakehouse, Reposición | Hecho asíncrono |

**Poscondiciones.** El saldo del lote en la ubicación aumentó; existe el movimiento; el dashboard lo refleja en menos de 5 s en el 95 % de los casos (QS-REN-03).

**Datos que cambian.** Movimiento, saldo por ubicación y lote, lote (vencimiento) — dueño: Inventario. Proyección y Lakehouse — copias de lectura.

**Hechos publicados.** "Recepción registrada", "Saldo cambiado".

**Consistencia.** Movimiento + saldo + evento: transacción local. Dashboard, Lakehouse y Reposición: eventual.

### Caminos alternos y de error

| ID | Situación | Comportamiento |
|---|---|---|
| A-ALT-1 | SKU inexistente o ubicación inválida | Se rechaza con el motivo; el operador corrige o escala. |
| A-ALT-2 | Ubicación llena | Se rechaza y se propone otra ubicación de la misma zona. |
| A-ALT-3 | Lote ya vencido | Se rechaza y se sugiere devolución al proveedor. |
| A-ALT-4 | Recepción duplicada | Se devuelve el resultado anterior; el saldo no cambia (idempotencia). |
| A-ALT-5 | Broker caído | La recepción se registra igual; el evento queda en el Outbox y se publica al recuperarse (ADR-008). |

---

## Flujo B — Riesgo de agotamiento y reposición

| Campo | Valor |
|---|---|
| Historias | HU-05, HU-06, HU-07 |
| Rol responsable | Briana Palacios |
| Diagramas | [actividad](../diagramas/flujo-b-actividad.svg) · [secuencia](../diagramas/flujo-b-secuencia.svg) |
| ADR relacionados | ADR-002, ADR-003, ADR-005, ADR-007 |

![Flujo B — actividad](../diagramas/flujo-b-actividad.svg)

![Flujo B — secuencia](../diagramas/flujo-b-secuencia.svg)

**Disparador.** Inventario publica "Saldo cambiado" tras una salida, ajuste o reserva.

**Precondiciones.** El SKU tiene mínimo, stock de seguridad y proveedor configurados en Reposición.

### Reglas de negocio

| Regla | Descripción | Ejemplo numérico |
|---|---|---|
| R-B1 Bajo mínimo | Un SKU está bajo mínimo cuando disponible + en tránsito < mínimo. | Mínimo 100, disponible 90, en tránsito 0 → bajo mínimo. |
| R-B2 Una alerta por SKU | Si ya hay una alerta abierta, se actualiza; no se crea otra. | Dos salidas seguidas del mismo SKU → una sola alerta. |
| R-B3 Cantidad sugerida | (demanda diaria promedio × tiempo de entrega) + stock de seguridad + mínimo − disponible − en tránsito. | 10/día × 5 días + 30 + 100 − 90 − 0 = 90 unidades. |
| R-B4 Demanda promedio | Promedio de salidas diarias de las últimas 4 semanas. [SUPUESTO] | 280 unidades en 28 días → 10/día. |
| R-B5 Límite de aprobación | El planificador aprueba hasta USD 2.000; sobre ese monto aprueba el aprobador de compras. [SUPUESTO] | Sugerencia de USD 3.000 → requiere aprobador. |
| R-B6 Separación de funciones | Nadie aprueba su propia sugerencia por encima de USD 2.000. | El planificador no aprueba su sugerencia de USD 2.500. |
| R-B7 Recalcular antes de crear | Al aprobar, Reposición vuelve a leer el disponible autorizado en Inventario. | El dashboard mostraba 90, Inventario dice 120 → la cantidad se recalcula. |

### Pasos

| # | Paso | Capacidad responsable | Tipo |
|---|---|---|---|
| 1 | Inventario publica "Saldo cambiado". | Inventario → Broker | Hecho asíncrono |
| 2 | Reposición descarta el hecho si ya lo procesó. | Reposición | Interno |
| 3 | Reposición evalúa R-B1 y crea o actualiza la alerta (R-B2). | Reposición | Transacción local |
| 4 | Reposición calcula la sugerencia (R-B3, R-B4) y publica "Sugerencia creada". | Reposición → Broker | Hecho asíncrono |
| 5 | La proyección muestra la alerta y la sugerencia en el dashboard. | Proyección | Eventual |
| 6 | El planificador abre el detalle y aprueba o rechaza. | Capa de aplicación → Reposición | Comando síncrono |
| 7 | Reposición verifica rol y monto (R-B5, R-B6). | Reposición | Interno |
| 8 | Reposición consulta el disponible autorizado (R-B7). | Reposición → Inventario | Consulta síncrona |
| 9 | Reposición aprueba y crea la orden de compra en una transacción; publica "Orden de compra creada". | Reposición | Transacción local + hecho |
| 10 | El dashboard muestra el estado y enlaza al detalle de la sugerencia. | Proyección, capa de aplicación | Eventual |

**Poscondiciones.** Existe una orden de compra Aprobada, o la sugerencia queda Rechazada con motivo o pendiente de aprobador.

**Datos que cambian.** Alerta, sugerencia, orden de compra — dueño: Reposición y compras. Ningún saldo cambia: Reposición solo lee a Inventario.

**Hechos publicados.** "Alerta bajo mínimo", "Alerta cerrada", "Sugerencia de reposición creada", "Sugerencia rechazada", "Orden de compra creada".

**Consistencia.** Detección y sugerencia: eventual (95 % en < 60 s, QS-REN-04). Aprobación + orden: transacción local en Reposición.

### Caminos alternos y de error

| ID | Situación | Comportamiento |
|---|---|---|
| B-ALT-1 | Sugerencia rechazada | Se exige motivo; no se crea orden; la alerta sigue abierta. |
| B-ALT-2 | Proveedor sin catálogo o inactivo | La sugerencia queda "sin proveedor" y se avisa al planificador. |
| B-ALT-3 | Varias alertas del mismo SKU | Se actualiza la alerta y la sugerencia existentes (R-B2). |
| B-ALT-4 | Aprobación sobre el monto permitido | Se bloquea y pasa al aprobador de compras (R-B5, R-B6). |
| B-ALT-5 | Hecho duplicado | Se ignora por su identificador (QS-CON-02). |

---

## Flujo C — Reserva, FEFO y despacho

| Campo | Valor |
|---|---|
| Historias | HU-08, HU-09, HU-10 |
| Rol responsable | Mattias Carvajal |
| Diagramas | [actividad](../diagramas/flujo-c-actividad.svg) · [secuencia](../diagramas/flujo-c-secuencia.svg) |
| ADR relacionados | ADR-002, ADR-003, ADR-004, ADR-006, ADR-007 |

![Flujo C — actividad](../diagramas/flujo-c-actividad.svg)

![Flujo C — secuencia](../diagramas/flujo-c-secuencia.svg)

### Disparador
El coordinador de despacho confirma un pedido para preparación desde el dashboard. La capa de aplicación envía la acción a Fulfillment, que es la capacidad dueña.

### Precondiciones
- El pedido existe en Fulfillment con SKU, cantidad y fecha de entrega comprometida.
- Los SKU y ubicaciones existen en Catálogo.
- Inventario tiene saldos por lote con fecha de vencimiento registrada (Flujo A).

### Regla FEFO (vive en Inventario, ADR-004 y ADR-007)

| Regla | Descripción | Ejemplo numérico |
|---|---|---|
| R-C1 Elegibilidad | Un lote es elegible si no está vencido y su vencimiento es posterior a la fecha de entrega del pedido. | Entrega el 15/01: el lote que vence el 12/01 se excluye. |
| R-C2 Orden | Los lotes elegibles se ordenan por fecha de vencimiento ascendente (First Expired, First Out). | Lotes que vencen el 10/02 y el 25/03: se usa primero el del 10/02. |
| R-C3 Desempate | Si dos lotes vencen el mismo día, se usa primero el de recepción más antigua. | Ambos vencen el 10/02; recibidos el 02/12 y el 05/12: va primero el del 02/12. |
| R-C4 Reparto | Si un lote no alcanza, se completa con el siguiente lote elegible en orden FEFO. | Piden 30; lote A tiene 20 y lote B 50: se asignan 20 de A y 10 de B. |
| R-C5 Parcial | Si el total elegible no alcanza y el pedido admite parcial, se reserva lo disponible; si no lo admite, se rechaza. | Piden 30, elegibles 18: reserva parcial de 18 o rechazo. |
| R-C6 Expiración | Una reserva que no se consume en 24 h se libera y el stock vuelve a estar disponible. [SUPUESTO: plazo a validar con Briana] | Reservada el lunes 10:00 sin picking: se libera el martes 10:00. |

### Cómo se evita asignar dos veces el mismo lote (concepto)
- Inventario es el **único escritor** de reservas y saldos. Ningún otro servicio descuenta stock.
- La selección FEFO, la creación de la reserva y el descuento del disponible del lote ocurren en **una sola transacción local**.
- Las reservas que compiten por el mismo lote se atienden **una a la vez** (Inventario serializa el acceso a cada lote). Si el disponible cambió mientras se calculaba, la selección se repite con el saldo nuevo.
- Por eso la reserva es **síncrona** (ADR-004): Fulfillment necesita saber en el momento si hay stock antes de crear la tarea de preparación.

### Pasos

| # | Paso | Capacidad responsable | Tipo |
|---|---|---|---|
| 1 | El coordinador confirma el pedido para preparación. | Capa de aplicación → Fulfillment | Comando síncrono |
| 2 | Fulfillment solicita la reserva (SKU, cantidad, fecha de entrega). | Fulfillment → Inventario | Comando síncrono |
| 3 | Inventario filtra lotes elegibles y aplica FEFO (R-C1 a R-C4). | Inventario | Interno |
| 4 | Inventario crea la reserva, descuenta el disponible y guarda "Stock reservado" en el Outbox, en una transacción. | Inventario | Transacción local |
| 5 | Inventario responde: confirmada, parcial o rechazada. | Inventario → Fulfillment | Respuesta inmediata |
| 6 | El relay publica "Stock reservado"; la proyección actualiza disponible vs reservado. | Inventario → Broker → Proyección | Hecho asíncrono |
| 7 | Fulfillment crea la tarea de preparación con lotes y ubicaciones. Pedido = En preparación. | Fulfillment | Interno |
| 8 | El preparador confirma el picking. | Capa de aplicación → Fulfillment | Comando síncrono |
| 9 | Fulfillment pide consumir la reserva; Inventario registra la salida y marca la reserva Consumida. | Fulfillment → Inventario | Comando síncrono + transacción local |
| 10 | Fulfillment solicita el despacho a Flota a través del Circuit Breaker. Pedido = Despacho solicitado. | Fulfillment → Flota | Comando síncrono |
| 11 | Flota asigna AMR o camión y muelle y calcula la ruta. | Flota | Interno |
| 12 | Flota publica "Despacho asignado", el progreso y "Despacho completado". | Flota → Broker | Hecho asíncrono |
| 13 | Fulfillment consume "Despacho completado" y cambia el pedido a Despachado; publica "Pedido despachado". | Fulfillment | Hecho asíncrono |

### Poscondiciones
- El pedido queda en Despachado (camino normal), en espera de stock o en Despacho solicitado (caminos alternos).
- El stock reservado y luego consumido sale del lote correcto según FEFO.
- La proyección del dashboard refleja disponible, reservado, estado del pedido y ocupación de muelles con consistencia eventual.

### Datos que cambian y su dueño

| Dato | Cambio | Dueño (único escritor) |
|---|---|---|
| Reserva | Solicitada → Confirmada / Parcial / Rechazada → Consumida o Liberada | Inventario |
| Saldo disponible del lote | Baja al reservar; el saldo físico baja al registrar la salida | Inventario |
| Movimiento de salida | Se crea al consumir la reserva | Inventario |
| Pedido | Creado → Reservado → En preparación → Preparado → Despacho solicitado → Despachado | Fulfillment |
| Tarea de preparación | Se crea y se completa | Fulfillment |
| Asignación de AMR, camión, muelle y ruta | Se crea y actualiza | Flota |
| Proyección del dashboard | Se actualiza con los hechos | Copia de lectura, nunca fuente |

### Hechos de negocio publicados
- Inventario: "Stock reservado", "Reserva rechazada", "Salida registrada", "Reserva liberada".
- Flota: "Despacho asignado", "Progreso de despacho", "Despacho en espera", "Despacho completado".
- Fulfillment: "Pedido reservado", "Pedido despachado".

### Consistencia

| Operación | Tipo | Por qué |
|---|---|---|
| Reserva y descuento del disponible | Transacción local (inmediata) | Evita prometer el mismo stock dos veces. |
| Salida y reserva consumida | Transacción local (inmediata) | El saldo físico y la reserva deben cuadrar siempre. |
| Pedido despachado | Eventual | Depende del hecho que publica Flota; unos segundos de retraso no afectan la operación. |
| Dashboard | Eventual | Es una proyección; muestra la antigüedad del dato (ADR-005). |

### Caminos alternos y de error

| ID | Situación | Comportamiento |
|---|---|---|
| C-ALT-1 | Stock insuficiente | Reserva parcial si el pedido lo admite (R-C5); si no, rechazo y el pedido queda en espera de stock. El coordinador ve el aviso. |
| C-ALT-2 | El único lote disponible vence antes de la fecha de entrega | El lote no es elegible (R-C1); se trata como stock insuficiente. |
| C-ALT-3 | AMR o camión no disponible | Flota deja la solicitud en cola, publica "Despacho en espera" y asigna cuando se libera un recurso. |
| C-ALT-4 | Flota caída o lenta | El Circuit Breaker se abre; el pedido queda en Despacho solicitado y se reintenta con la misma solicitud, sin duplicar el despacho (ADR-006). |
| C-ALT-5 | Dos pedidos piden el mismo lote al mismo tiempo | Inventario los atiende uno a la vez; el segundo recibe el siguiente lote FEFO o reserva parcial. |
| C-ALT-6 | La reserva no se consume a tiempo | Se libera (R-C6) y se publica "Reserva liberada"; Fulfillment debe volver a reservar. |

---

## HU-11 — Telemetría de flota

| Campo | Valor |
|---|---|
| Historia | HU-11 |
| Rol responsable | Ramsés Díaz |
| Diagrama | [secuencia](../diagramas/telemetria-secuencia.svg) |
| ADR relacionados | ADR-001, ADR-008 |

![Telemetría — secuencia](../diagramas/telemetria-secuencia.svg)

- Los AMR reportan posición, batería y estado cada 2 s; los camiones en ruta, posición y hora estimada cada 60 s. Todo entra por el **Gateway de telemetría**, que normaliza los formatos y se lo pasa a Flota.
- Flota conserva la **última posición conocida** y el progreso de cada despacho, y publica posiciones agregadas al broker. La proyección de lectura actualiza la planta interna, el patio y los muelles (consistencia eventual, < 5 s en el 95 %).
- **Si la telemetría se interrumpe más de 30 s**, el dashboard muestra el AMR como "sin señal" con su última posición y la hora de esa posición (ADR-008, QS-DIS-04). Ningún pedido cambia de estado por falta de telemetría.
- **Si el volumen crece** y hay más de 1.000 mensajes pendientes por más de 1 minuto, se agregan consumidores de telemetría sin tocar otras capacidades (QS-ESC-01).

---

## Lista de verificación de los flujos

- [x] Cada flujo tiene diagrama de actividad con carriles, decisiones y caminos alternos.
- [x] Cada flujo tiene diagrama de secuencia con participantes del C4 nivel 2, flechas síncronas y asíncronas y transacción local en recuadro.
- [x] Cada ficha tiene disparador, precondiciones, pasos, poscondiciones, datos y dueño, hechos publicados, consistencia y al menos 2 caminos alternos (A: 5, B: 5, C: 6).
- [x] Ningún diagrama muestra a un servicio escribiendo datos de otro: Reposición solo lee a Inventario; Flota no cambia el pedido; Fulfillment no descuenta stock.
- [x] Participantes con los mismos nombres del [glosario](../../README.md#glosario) y del C4 nivel 2.
- [ ] Reglas marcadas [SUPUESTO] (R-B4, R-B5, R-C6) pendientes de validar con operaciones.
