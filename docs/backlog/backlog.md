# Product backlog priorizado

| Campo | Valor |
|---|---|
| Historias | HA-03, HA-17 |
| Rol responsable | Briana Palacios (Product Owner) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Prioridad con MoSCoW (Must, Should, Could, Won't). Puntos en Fibonacci, que miden el esfuerzo de **diseño** de la historia, no de implementación. Los criterios de aceptación son de negocio: no mencionan APIs ni tecnología.

## 1. Backlog ordenado por prioridad

| Orden | ID | Historia | Épica | Módulo dueño | Prioridad | Puntos | Sprint de diseño |
|---|---|---|---|---|---|---|---|
| 1 | HU-02 | Registrar recepción | E2 | Inventario | Must | 5 | S2 |
| 2 | HU-08 | Reservar stock con FEFO | E4 | Inventario | Must | 8 | S2 |
| 3 | HU-03 | Consultar existencias por ubicación y lote | E2 | Inventario | Must | 3 | S2 |
| 4 | HU-05 | Alerta bajo mínimo | E3 | Reposición y compras | Must | 3 | S2 |
| 5 | HU-06 | Sugerencia de reposición | E3 | Reposición y compras | Must | 5 | S2 |
| 6 | HU-07 | Aprobar sugerencia y generar orden de compra | E3 | Reposición y compras | Must | 5 | S2 |
| 7 | HU-09 | Tarea de preparación con lotes y ubicaciones | E4 | Fulfillment | Must | 5 | S2 |
| 8 | HU-01 | Catálogo y ubicaciones | E1 | Catálogo | Must | 3 | S2 |
| 9 | HU-15 | Roles y permisos | E7 | Transversal (cada capacidad) | Must | 5 | S3 |
| 10 | HU-12 | Dashboard de indicadores, alertas y flujo de pedidos | E6 | Capa de aplicación + proyección | Must | 8 | S4 |
| 11 | HU-04 | Transferencias y ajustes con motivo | E2 | Inventario | Should | 3 | S2 |
| 12 | HU-10 | Solicitar despacho y asignar AMR, camión y muelle | E5 | Flota | Should | 5 | S2 |
| 13 | HU-13 | Planta interna y externa | E6 | Capa de aplicación + proyección | Should | 5 | S4 |
| 14 | HU-11 | Progreso y telemetría de flota | E5 | Flota | Could | 5 | S3 |
| 15 | HU-14 | Analítica histórica | E7 | Analítica | Could | 5 | S4 |

Todas las historias "Must" están dentro del MVP ([mvp.md](../vision/mvp.md)).

## 2. Historias con criterios de aceptación

### HU-01 · Catálogo y ubicaciones
**Como** administrador **quiero** registrar productos, SKU, categorías, bodegas, zonas y ubicaciones **para** que todo movimiento use un maestro único.
- **CA1.** Dado un SKU nuevo con categoría y unidad, cuando lo registro, entonces queda disponible para recepciones.
- **CA2.** Dado un SKU existente, cuando intento registrar otro con el mismo código, entonces el sistema lo rechaza.
- **CA3.** Dada una ubicación con capacidad de 40 pallets, cuando la registro dentro de una zona, entonces aparece en la bodega con su capacidad.
- **CA4.** Dada una categoría, cuando le asigno "controla vencimiento: sí", entonces toda recepción de sus SKU exige fecha de vencimiento.

### HU-02 · Registrar recepción
**Como** operador de recepción **quiero** registrar producto, lote, cantidad, ubicación y vencimiento **para** que el stock quede actualizado por lote.
- **CA1.** Dado un SKU válido y una ubicación con espacio, cuando registro 100 unidades del lote L-501, entonces el saldo de esa ubicación y lote sube en 100 y queda un movimiento de entrada.
- **CA2.** Dado un SKU que no existe en Catálogo, cuando registro la recepción, entonces se rechaza con el motivo.
- **CA3.** Dado un lote con fecha de vencimiento anterior a hoy, cuando lo registro, entonces se rechaza y se sugiere registrarlo como devolución al proveedor.
- **CA4.** Dada una recepción ya registrada, cuando se envía de nuevo la misma recepción, entonces el saldo no cambia (no se duplica).
- **CA5.** Dada una recepción registrada, cuando pasan 5 segundos, entonces el dashboard muestra el nuevo saldo en el 95 % de los casos (QS-REN-03).

### HU-03 · Consultar existencias por ubicación y lote
**Como** supervisor de bodega **quiero** consultar el saldo por ubicación y lote con su historial **para** saber exactamente qué hay y dónde.
- **CA1.** Dado un SKU con 3 lotes en 2 ubicaciones, cuando lo consulto, entonces veo cada combinación ubicación-lote con su saldo, reservado y vencimiento.
- **CA2.** Dado un lote, cuando consulto su historial, entonces veo cada movimiento con fecha, tipo, cantidad y usuario.
- **CA3.** Dada carga normal, cuando consulto, entonces la respuesta llega en menos de 300 ms en el 95 % de los casos (QS-REN-01).

### HU-04 · Transferencias y ajustes con motivo
**Como** supervisor de bodega **quiero** transferir stock entre ubicaciones y ajustar diferencias con motivo **para** que el sistema refleje la bodega real.
- **CA1.** Dadas 20 unidades del lote L-501 en A-01, cuando transfiero 5 a B-03, entonces A-01 queda con 15 y B-03 con 5, con un solo movimiento de transferencia.
- **CA2.** Dado un ajuste sin motivo, cuando lo registro, entonces se rechaza.
- **CA3.** Dado un ajuste mayor a 50 unidades o al 5 % del lote, cuando lo registro, entonces queda pendiente de un segundo supervisor.
- **CA4.** Dado un ajuste aprobado, cuando consulto la auditoría, entonces veo quién, cuándo, motivo, cantidad anterior y nueva.

### HU-05 · Alerta bajo mínimo
**Como** planificador de compras **quiero** recibir una alerta cuando un SKU queda bajo su mínimo **para** reponer antes del quiebre.
- **CA1.** Dado un SKU con mínimo 100 y disponible 120, cuando una salida lo deja en 90, entonces se genera una alerta "bajo mínimo".
- **CA2.** Dado un SKU con una alerta abierta, cuando baja otra vez, entonces no se crea una segunda alerta: se actualiza la existente.
- **CA3.** Dado un SKU bajo mínimo, cuando una recepción lo sube sobre el mínimo, entonces la alerta se cierra.

### HU-06 · Sugerencia de reposición
**Como** planificador de compras **quiero** una sugerencia de compra calculada **para** decidir rápido cuánto pedir y a quién.
- **CA1.** Dada una alerta, cuando se calcula la sugerencia, entonces la cantidad = (demanda diaria promedio × tiempo de entrega del proveedor) + stock de seguridad + mínimo − disponible − en tránsito.
- **CA2.** Dado un SKU con demanda 10/día, tiempo de entrega 5 días, stock de seguridad 30, mínimo 100, disponible 90 y en tránsito 0, cuando se calcula, entonces sugiere 90 unidades.
- **CA3.** Dado un SKU sin proveedor asignado, cuando se calcula, entonces la sugerencia queda "sin proveedor" y avisa al planificador.
- **CA4.** Dada una sugerencia abierta, cuando llega otro cambio de saldo del mismo SKU, entonces se recalcula la misma sugerencia (no se duplica).

### HU-07 · Aprobar sugerencia y generar orden de compra
**Como** aprobador de compras **quiero** aprobar o rechazar sugerencias **para** que solo se compre lo autorizado.
- **CA1.** Dada una sugerencia de USD 1.500, cuando el planificador la aprueba, entonces se crea la orden de compra en estado Aprobada.
- **CA2.** Dada una sugerencia de USD 3.000 creada por el planificador, cuando él mismo intenta aprobarla, entonces se bloquea y se pide un aprobador.
- **CA3.** Dada una sugerencia, cuando el aprobador la rechaza, entonces debe escribir un motivo y no se crea orden.
- **CA4.** Dada una orden creada, cuando miro el dashboard, entonces veo su estado y puedo navegar al detalle de la sugerencia.

### HU-08 · Reservar stock con FEFO
**Como** coordinador de despacho **quiero** que el stock de un pedido se reserve por FEFO **para** despachar primero lo que vence primero.
- **CA1.** Dado un SKU con lotes que vencen el 10/02 y el 25/03, cuando se reservan 30 unidades, entonces se asignan primero las del lote que vence el 10/02.
- **CA2.** Dado un pedido con entrega el 15/01 y un lote que vence el 12/01, cuando se reserva, entonces ese lote no se usa.
- **CA3.** Dado stock elegible de 18 y un pedido de 30 que admite parcial, cuando se reserva, entonces se reservan 18 y se informa el faltante de 12.
- **CA4.** Dados dos pedidos que piden al mismo tiempo las últimas 10 unidades de un lote, cuando se reservan, entonces solo uno las obtiene.
- **CA5.** Dada carga normal, cuando se solicita una reserva, entonces se confirma en menos de 800 ms en el 95 % de los casos (QS-REN-02).

### HU-09 · Tarea de preparación con lotes y ubicaciones
**Como** preparador **quiero** una tarea que diga qué lote recoger y de qué ubicación **para** no buscar ni equivocarme de lote.
- **CA1.** Dada una reserva confirmada, cuando se crea la tarea, entonces lista cada línea con SKU, lote, ubicación y cantidad.
- **CA2.** Dada una tarea, cuando confirmo el picking, entonces la reserva se consume y se registra la salida.
- **CA3.** Dada una reserva que no se consume en 24 h, cuando vence el plazo, entonces se libera y el coordinador recibe aviso.

### HU-10 · Solicitar despacho y asignar AMR, camión y muelle
**Como** coordinador de despacho **quiero** solicitar el despacho de un pedido preparado **para** que se le asigne transporte y muelle.
- **CA1.** Dado un pedido preparado y un muelle libre, cuando solicito despacho, entonces se asigna AMR o camión y muelle, y el pedido pasa a Despacho solicitado.
- **CA2.** Dado que no hay AMR ni camión libre, cuando solicito despacho, entonces queda en espera y se asigna al liberarse un recurso.
- **CA3.** Dado que Flota no responde, cuando solicito despacho, entonces el pedido no se pierde y se reintenta sin duplicar el despacho.

### HU-11 · Progreso y telemetría de flota
**Como** coordinador de despacho **quiero** ver la posición y el estado de AMR y camiones **para** anticipar retrasos.
- **CA1.** Dado un AMR que reporta cada 2 s, cuando lo veo en el dashboard, entonces su posición tiene menos de 5 s de atraso en el 95 % de los casos.
- **CA2.** Dado un AMR que deja de reportar 30 s, cuando lo veo, entonces aparece "sin señal" con su última posición y hora.
- **CA3.** Dado un despacho, cuando Flota reporta "completado", entonces el pedido pasa a Despachado.

### HU-12 · Dashboard de indicadores, alertas y flujo de pedidos (refinada en HA-17)
**Como** gerente de operaciones **quiero** ver indicadores, alertas y el flujo de pedidos **para** decidir con la operación a la vista.
- **CA1.** Dado el dashboard abierto, cuando cambia un saldo, entonces stock disponible vs reservado se actualiza en menos de 5 s en el 95 % de los casos.
- **CA2.** Dado un dato con más de 15 s sin actualizarse, cuando lo veo, entonces aparece el aviso "datos con N s de antigüedad".
- **CA3.** Dada una alerta bajo mínimo, cuando hago clic, entonces navego al detalle de la sugerencia de reposición.
- **CA4.** Dado un usuario sin permiso de aprobación, cuando ve una sugerencia, entonces no ve el botón Aprobar.
- **CA5.** Dado el dashboard, cuando lo uso, entonces nunca modifica datos por sí mismo: toda acción va a la capacidad dueña.

### HU-13 · Planta interna y externa (refinada en HA-17)
**Como** supervisor de bodega **quiero** ver la bodega y el patio dibujados **para** ubicar lotes, AMR, camiones y muelles.
- **CA1.** Dada la planta interna, cuando la abro, entonces veo racks con sus lotes coloreados por cercanía al vencimiento (rojo < 30 días).
- **CA2.** Dada la planta interna, cuando un AMR se mueve, entonces su posición cambia con menos de 5 s de atraso.
- **CA3.** Dada la planta externa, cuando la abro, entonces veo cada muelle como libre, ocupado o reservado y los camiones con hora estimada.
- **CA4.** Dadas ambas vistas, cuando las uso, entonces comparten la barra de alertas y los indicadores principales.

### HU-14 · Analítica histórica (refinada en HA-17)
**Como** analista **quiero** consultar rotación, quiebres, vencimientos y puntualidad **para** detectar tendencias.
- **CA1.** Dado un mes cerrado, cuando consulto la rotación, entonces se calcula como salidas del periodo / inventario promedio.
- **CA2.** Dado el día de hoy, cuando consulto lotes por vencer, entonces veo las unidades que vencen en los próximos 30 días.
- **CA3.** Dada cualquier consulta analítica, cuando la ejecuto, entonces no afecta el rendimiento de Inventario (no consulta su base).

### HU-15 · Roles y permisos
**Como** administrador **quiero** asignar roles con permisos **para** proteger las operaciones sensibles.
- **CA1.** Dado un usuario con rol preparador, cuando intenta ajustar stock, entonces se rechaza.
- **CA2.** Dado cualquier ajuste o aprobación, cuando se ejecuta, entonces queda registrado en auditoría.
- **CA3.** Dado un intento no autorizado, cuando ocurre, entonces se rechaza y queda auditado (QS-SEG-01).

## 3. Historias habilitadoras de arquitectura (HA)

| ID | Historia | Rol responsable | Sprint | Artefacto |
|---|---|---|---|---|
| HA-01 | Visión | Briana Palacios | S1 | [vision.md](../vision/vision.md) |
| HA-02 | MVP y épicas | Briana Palacios | S1 | [mvp.md](../vision/mvp.md) |
| HA-03 | Backlog | Briana Palacios | S1 | Este archivo |
| HA-04 | Mapa de capacidades y límites | Sebastián Granja | S1 | [limites.md](../arquitectura/limites.md) |
| HA-05 | Riesgos | Ramsés Díaz | S1 | [riesgos.md](../sprints/riesgos.md) |
| HA-06 | Repositorio y tablero | José Rosero / Ramsés Díaz | S1 | [README](../../README.md), [tablero.md](../sprints/tablero.md) |
| HA-07 | C4 nivel 1-2 | Sebastián Granja | S2 | [c4-contexto](../diagramas/c4-contexto.svg), [c4-contenedores](../diagramas/c4-contenedores.svg) |
| HA-08 | C4 nivel 3 | Sebastián Granja / Mattias Carvajal | S2-S3 | [inventario](../diagramas/c4-componentes-inventario.svg), [fulfillment](../diagramas/c4-componentes-fulfillment.svg) |
| HA-09 | Propiedad de datos | José Rosero | S2 | [propiedad-datos.md](../arquitectura/propiedad-datos.md) |
| HA-10 | Diagramas de estado | Ramsés Díaz | S2 | [estados.md](../arquitectura/estados.md) |
| HA-11 | ADR-001 a 005 | Sebastián Granja | S2 | [docs/adr](../adr/) |
| HA-12 | Matriz de interacciones | José Rosero | S3 | [matriz.md](../interacciones/matriz.md) |
| HA-13 | Requisitos de calidad | Mattias Carvajal | S3 | [requisitos.md](../calidad/requisitos.md) |
| HA-14 | Informe de patrones | Mattias Carvajal | S3 | [informe.md](../patrones/informe.md) |
| HA-15 | Evidencia SOLID | Mattias Carvajal | S3 | [solid.md](../patrones/solid.md) |
| HA-16 | ADR-006 a 008 | Sebastián Granja | S3 | [docs/adr](../adr/) |
| HA-17 | Refinamiento HU-12 a 14 | Briana Palacios / José Rosero | S3 | Sección 2 de este archivo |
| HA-18 | Política de versionamiento | José Rosero / Ramsés Díaz | S4 | [ADR-009](../adr/ADR-009-versionamiento.md) |
| HA-19 | Matriz de trazabilidad | Briana Palacios / Sebastián Granja | S4 | [matriz.md](../trazabilidad/matriz.md) |
| HA-20 | Revisión integral | Sebastián Granja / Mattias Carvajal | S4 | [revision-integral.md](../trazabilidad/revision-integral.md) |
| HA-21 | Informe final y presentación | Ramsés Díaz | S4 | [docs/informe](../informe/) |

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-27 | Backlog inicial con 15 HU y 21 HA | HA-03 |
| 0.2 | 2026-11-27 | Refinamiento de HU-12, HU-13 y HU-14 | HA-17 |
| 1.0 | 2026-11-27 | Versión de entrega | HA-20 |
