# Fichas de los flujos de negocio

> Ramsés agrega la ficha del Flujo A y Briana la del Flujo B con este mismo formato (sección 9 del contexto común).

---

## Flujo C — Reserva, FEFO y despacho

| Campo | Valor |
|---|---|
| Historias | HU-08, HU-09, HU-10 |
| Autor | Mattias Carvajal |
| Revisor | Sebastián Granja |
| Versión | 0.1 |
| Fecha | 2026-11-24 |
| Diagramas | `docs/diagramas/flujo-c-actividad.puml`, `docs/diagramas/flujo-c-secuencia.puml` |
| ADR relacionados | ADR-002, ADR-003, ADR-004, ADR-006, ADR-007 |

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

### Lista de verificación
- [x] Diagrama de actividad con carriles, decisiones y caminos alternos.
- [x] Diagrama de secuencia con participantes del C4 nivel 2, flechas síncronas/asíncronas y transacción local en recuadro.
- [x] Al menos 2 caminos alternos (hay 6).
- [x] Ningún servicio escribe datos de otro: Flota no cambia el pedido; Fulfillment no descuenta stock.
- [ ] Nombres de participantes verificados contra el C4 nivel 2 de Sebastián y el glosario de José.
- [ ] Revisado por Sebastián.

**Pedir a otros:** a Sebastián, los nombres finales del C4 nivel 2; a Briana, validar R-C5 (pedidos que admiten parcial) y R-C6 (plazo de expiración); a José, este flujo para la matriz de interacciones.
