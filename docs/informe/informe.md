# Informe del Deber 2 — Smart Inventory

| Campo | Valor |
|---|---|
| Historia | HA-21 |
| Rol responsable | Ramsés Díaz (Scrum Master) |
| Elaborado por | Mattias Carvajal |
| Versión | 1.1 |
| Fecha | 2026-11-27 |

Este informe resume el paquete de diseño. Cada sección enlaza al artefacto completo en el repositorio, donde están el detalle, las fuentes de los diagramas y el historial de cambios.

<!-- pagebreak -->

## 1. Visión, MVP y backlog

> **Para** empresas de distribución con productos perecibles, **que necesitan** saber cuánto stock tienen, dónde y de qué lote, y despachar sin perder producto por vencimiento, **Smart Inventory es** una plataforma de inventario, fulfillment y operación logística **que** controla existencias por lote y ubicación, sugiere reposiciones, prepara pedidos con FEFO y coordina AMR, camiones y muelles desde un dashboard en vivo.

**Problema.** Stock llevado por SKU y no por lote (D1), vencimientos detectados tarde (D2), picking sin FEFO (D3), compras decididas tarde (D4), patio congestionado (D5) y ninguna vista única de la operación (D6). Hay 11 interesados identificados, entre ellos el gerente de operaciones, el supervisor de bodega, el planificador y el aprobador de compras, el coordinador de despacho, los proveedores y los transportistas. Detalle: [Visión](../vision/vision.md).

**Métricas de éxito a 6 meses:** −30 % de quiebres de stock, 0 lotes vencidos despachados, −40 % de unidades descartadas y ≥ 95 % de pedidos a tiempo.

**MVP.** Cubre el recorrido **recepción → actualización de stock → alerta → reposición**, más la reserva FEFO y una asignación básica de despacho. Quedan fuera la planta externa completa, la analítica predictiva y la integración real con el ERP. Detalle: [MVP y épicas](../vision/mvp.md).

| Épica | Historias | ¿MVP? |
|---|---|---|
| E1 Catálogo y ubicaciones | HU-01 | Sí |
| E2 Inventario por lote | HU-02, HU-03, HU-04 | Sí |
| E3 Reposición y compras | HU-05, HU-06, HU-07 | Sí |
| E4 Pedidos y fulfillment | HU-08, HU-09 | Sí |
| E5 Flota y operación | HU-10, HU-11 | Parcial |
| E6 Dashboard | HU-12, HU-13 | Sí, sin planta externa completa |
| E7 Analítica y seguridad | HU-14, HU-15 | Parcial |

**Backlog priorizado** (MoSCoW; los puntos miden esfuerzo de diseño). Cada historia tiene de 3 a 5 criterios de aceptación Dado/Cuando/Entonces con números: [Backlog completo](../backlog/backlog.md).

| # | ID | Historia | Dueño | Prioridad | Pts | Criterio de aceptación representativo |
|---|---|---|---|---|---|---|
| 1 | HU-02 | Registrar recepción | Inventario | Must | 5 | Recepción repetida no duplica el saldo |
| 2 | HU-08 | Reservar stock con FEFO | Inventario | Must | 8 | Lotes que vencen el 10/02 y el 25/03: se reserva primero el del 10/02 |
| 3 | HU-03 | Consultar existencias por ubicación y lote | Inventario | Must | 3 | p95 < 300 ms |
| 4 | HU-05 | Alerta bajo mínimo | Reposición | Must | 3 | Una sola alerta abierta por SKU |
| 5 | HU-06 | Sugerencia de reposición | Reposición | Must | 5 | 10/día × 5 días + 30 + 100 − 90 = 90 unidades |
| 6 | HU-07 | Aprobar y generar orden de compra | Reposición | Must | 5 | USD 3.000 creada por el planificador: necesita otro aprobador |
| 7 | HU-09 | Tarea de preparación | Fulfillment | Must | 5 | Reserva sin consumir en 24 h se libera |
| 8 | HU-01 | Catálogo y ubicaciones | Catálogo | Must | 3 | SKU duplicado se rechaza |
| 9 | HU-15 | Roles y permisos | Transversal | Must | 5 | 100 % de aprobaciones indebidas rechazadas y auditadas |
| 10 | HU-12 | Dashboard | Capa de aplicación | Must | 8 | Dato con más de 15 s muestra aviso de antigüedad |
| 11 | HU-04 | Transferencias y ajustes | Inventario | Should | 3 | Ajuste > 50 unidades requiere segundo supervisor |
| 12 | HU-10 | Solicitar despacho | Flota | Should | 5 | Flota caída: el pedido no se pierde ni se duplica |
| 13 | HU-13 | Planta interna y externa | Capa de aplicación | Should | 5 | AMR sin señal 30 s se muestra en gris |
| 14 | HU-11 | Telemetría de flota | Flota | Could | 5 | Posición con < 5 s de atraso en el 95 % |
| 15 | HU-14 | Analítica histórica | Analítica | Could | 5 | El cálculo no consulta bases operativas |

Además hay 21 historias de arquitectura (HA-01 a HA-21), una por cada artefacto de diseño.

## 2. Gestión del proyecto y sprints

| Integrante | Rol | Responsabilidades |
|---|---|---|
| Briana Palacios | Product Owner | Visión, MVP, backlog, criterios de aceptación, Flujo B |
| Ramsés Díaz | Scrum Master | Tablero, ceremonias, riesgos; Flujo A, estados, telemetría, informe |
| Sebastián Granja | Líder de arquitectura | Límites, C4, ADR, revisión integral |
| Mattias Carvajal | Equipo de diseño | Calidad, patrones, SOLID, seguridad, Flujo C, analítica |
| José Rosero | Equipo de diseño | Repositorio, propiedad de datos, interacciones, versionamiento, dashboard |

Joshua Rivadeneira se retiró del grupo en el Sprint 1; su parte (flujos UML y matriz) se redistribuyó (riesgo R-08).

| Sprint | Objetivo | Historias | Puntos | Incremento (etiqueta) | Lección de la retrospectiva |
|---|---|---|---|---|---|
| S1 (17–24 nov) | Visión, backlog, riesgos y límites candidatos | HA-01 a HA-06 | 19 | diseno-v0.1 | Fijar los nombres en un glosario antes de dibujar |
| S2 (comprimido, 24–27 nov) | C4, propiedad de datos, flujos A, B y C, estados, ADR-001 a 005 | HU-01 a HU-10, HA-07 a HA-11 | 66 | diseno-v0.2 | Compilar cada diagrama antes de subirlo |
| S3 (comprimido, 27 nov) | Interacciones, calidad, patrones, SOLID, seguridad, ADR-006 a 008 | HU-11, HU-15, HA-12 a HA-17 | 33 | diseno-v0.3 | Validar los umbrales con datos reales |
| S4 (comprimido, 27 nov) | Dashboard, versionamiento, trazabilidad, revisión, informe | HU-12 a HU-14, HA-18 a HA-21 | 32 | diseno-v1.0 | Revisión cruzada antes de cada review |

El plan original era de cuatro sprints de dos semanas (17 nov 2026 – 11 ene 2027). Los sprints 2 a 4 se comprimieron por la fecha de entrega y la disponibilidad del equipo; el registro lo dice así y no simula ceremonias. Se completaron 150 de 150 puntos. Cada sprint tiene su planning, review y retrospectiva en el repositorio: [Sprint 1](../sprints/sprint-1/sprint-1.md) · [Sprint 2](../sprints/sprint-2/sprint-2.md) · [Sprint 3](../sprints/sprint-3/sprint-3.md) · [Sprint 4](../sprints/sprint-4/sprint-4.md) · [Tablero](../sprints/tablero.md) · [Riesgos](../sprints/riesgos.md).

**Definición de terminado:** la historia cumple sus criterios y está vinculada a su módulo; los diagramas o ADR afectados están actualizados, con encabezado y tabla de historial; el cambio está en un commit que cita la historia; el sprint cierra con una etiqueta de versión.

**Riesgos principales** (12 registrados): R-08 disponibilidad del equipo (ocurrió: un integrante se retiró), R-04 nombres inconsistentes entre diagramas (mitigado con el glosario), RT-01 doble reserva del mismo lote (mitigado con ADR-004) y RT-02 pérdida de hechos si cae el broker (mitigado con Outbox).

<!-- pagebreak -->

## 3. Arquitectura: límites y C4

Smart Inventory es un **monolito modular con límites por capacidad**, preparado para separarse en microservicios. Cada capacidad es dueña de sus datos y solo se comunica por interacciones explícitas. El dashboard lee una proyección y nunca es fuente de verdad. Detalle: [Documento de arquitectura](../arquitectura/README.md) · [Límites](../arquitectura/limites.md).

### 3.1 Capacidades y por qué cada límite

| Capacidad | Responsabilidad | Datos propios | Por qué es un límite |
|---|---|---|---|
| Catálogo y ubicaciones | Maestro de SKU y espacio físico | SKU, categoría, bodega, zona, ubicación | Vocabulario de maestros; cambia poco |
| Inventario | Verdad del stock por ubicación y lote | Saldo, lote, movimiento, reserva | La reserva compite con el saldo: debe ser un solo dueño |
| Reposición y compras | Comprar a tiempo y con control | Mínimo, alerta, sugerencia, proveedor, orden de compra | Políticas de compra cambian seguido; puede fallar sin detener la bodega |
| Pedidos y fulfillment | Pedido desde su creación hasta el despacho | Pedido, línea, tarea de preparación | Ciclo de vida propio; escala en temporada alta |
| Flota y operación | Movimiento físico | AMR, ruta, telemetría, camión, muelle, cita de patio | Telemetría de alto volumen y proveedores externos inestables |
| Dashboard / capa de aplicación | Mostrar y dirigir cada acción a su dueño | Ninguno (lee una copia) | Cambia con la interfaz; lectura escalable |
| Analítica | Histórico e indicadores | Copia histórica | Cálculos pesados fuera de la operación |

**Despliegue (ADR-001).** En el MVP, Catálogo, Inventario, Reposición, Fulfillment y la capa de aplicación van en **un monolito modular** con un esquema de base y permisos por módulo. Desde el inicio se separan **Flota con su Gateway de telemetría** (20 mensajes/s y proveedores externos), la **proyección de lectura** y el **Lakehouse**. Inventario se separaría si supera 600 pedidos/h sostenidos.

**Responsabilidades disputadas.** La reserva y la selección FEFO son de Inventario. El estado "Despachado" lo cambia Fulfillment cuando Flota publica "Despacho completado". La alerta bajo mínimo es de Reposición, porque el mínimo es su dato.

<!-- landscape -->

### 3.2 C4 nivel 1 — Contexto

![C4 contexto](../diagramas/c4-contexto.svg)

<!-- portrait -->

### 3.3 C4 nivel 2 — Contenedores

![C4 contenedores](../diagramas/c4-contenedores.svg)

| Contenedor | Tecnología candidata | Por qué |
|---|---|---|
| Bases de Catálogo, Inventario, Reposición y Fulfillment | PostgreSQL, un esquema por capacidad | Transacción ACID para movimiento + saldo + Outbox |
| Base de Flota | Series de tiempo (p. ej. TimescaleDB) | Telemetría consultada por rango de tiempo |
| Broker de eventos | Apache Kafka | Retiene hechos: la proyección y el Lakehouse pueden reconstruirse |
| Proyección de lectura | Base documental | Vistas armadas por pantalla, réplicas de lectura |
| Lakehouse | Objetos + Delta Lake o Iceberg | Datos relacionales y no relacionales fuera de la operación |

<!-- landscape -->

### 3.4 C4 nivel 3 — Componentes de Inventario

![C4 componentes de Inventario](../diagramas/c4-componentes-inventario.svg)

<!-- portrait -->

Puertos de entrada separados (consulta, reserva, movimientos, ajuste), dominio con Strategy (FEFO) y State (reserva), y puertos de salida con adaptadores (repositorio, Outbox, Catálogo). El nivel 3 de Fulfillment está en el repositorio: [C4 componentes de Fulfillment](../diagramas/c4-componentes-fulfillment.svg).

### 3.5 Propiedad de datos

Cada dato tiene **un solo escritor**; los demás lo consultan o se enteran por un hecho. Los 25 datos están en [Propiedad de datos](../arquitectura/propiedad-datos.md). Los que pide el enunciado:

| Dato | Fuente autorizada | Cómo se entera el resto |
|---|---|---|
| SKU y ubicación | Catálogo | Consulta inmediata para validar |
| Saldo y lote | Inventario | Hecho "Saldo cambiado"; consulta al aprobar o reservar |
| Reserva | Inventario | Respuesta inmediata a Fulfillment |
| Pedido | Fulfillment | Hechos "Pedido reservado / despachado" |
| Orden de compra | Reposición | Hecho "Orden de compra creada" |
| Telemetría | Flota | Hecho "Posición agregada" |
| Indicadores del dashboard | Proyección (copia) | Nunca es fuente; muestra su antigüedad |

**Interacciones inmediatas:** registrar recepción, validar SKU, reservar, consumir reserva, aprobar y solicitar despacho. **Asíncronas:** cambios de saldo, alertas, sugerencias, progreso de despacho, proyección y Lakehouse.

<!-- landscape -->

## 4. Flujos de negocio e interacciones

Cada flujo tiene un diagrama de actividad con carriles, un diagrama de secuencia con los participantes del C4 nivel 2 y una ficha con reglas, pasos, datos y caminos alternos: [Fichas de los flujos](../arquitectura/flujos.md). En las secuencias, la flecha llena es síncrona, la abierta es un hecho asíncrono y el recuadro es una transacción local.

### 4.1 Flujo A — Recepción y actualización de existencias

![Flujo A — secuencia](../diagramas/flujo-a-secuencia.svg)

<!-- portrait -->

Inventario valida SKU y ubicación con Catálogo y guarda **movimiento, saldo y evento en el Outbox en una sola transacción local**. El relay publica "Recepción registrada" y "Saldo cambiado"; la proyección, el Lakehouse y Reposición reaccionan de forma eventual. Si cae el broker, la recepción se registra igual y el evento sale al recuperarse. Una recepción repetida no cambia el saldo. Caminos alternos: SKU inválido, ubicación llena, lote vencido, duplicado y broker caído. Diagrama de actividad: [Flujo A — actividad](../diagramas/flujo-a-actividad.svg).

### 4.2 Flujo B — Riesgo de agotamiento y reposición

![Flujo B — secuencia](../diagramas/flujo-b-secuencia.svg)

| Regla | Descripción |
|---|---|
| R-B1 | Bajo mínimo si disponible + en tránsito < mínimo |
| R-B2 | Una sola alerta abierta por SKU; se actualiza, no se duplica |
| R-B3 | Cantidad = demanda diaria × tiempo de entrega + stock de seguridad + mínimo − disponible − en tránsito |
| R-B5 / R-B6 | El planificador aprueba hasta USD 2.000 y nunca su propia sugerencia por encima de ese monto [SUPUESTO] |
| R-B7 | Antes de crear la orden, Reposición vuelve a leer el disponible en Inventario (no usa el dato del dashboard) |

Reposición **solo lee** a Inventario: ningún saldo cambia en este flujo. Diagrama de actividad: [Flujo B — actividad](../diagramas/flujo-b-actividad.svg).

### 4.3 Flujo C — Reserva, FEFO y despacho

![Flujo C — actividad](../diagramas/flujo-c-actividad.svg)

| Regla FEFO (en Inventario) | Ejemplo |
|---|---|
| R-C1 Solo lotes no vencidos y que vencen después de la entrega | Entrega el 15/01: el lote que vence el 12/01 se excluye |
| R-C2 Orden por vencimiento ascendente | El lote del 10/02 sale antes que el del 25/03 |
| R-C4 Si un lote no alcanza, se completa con el siguiente | Piden 30; A tiene 20 y B 50: 20 de A y 10 de B |
| R-C5 Reserva parcial si el pedido la admite | Piden 30, hay 18: reserva 18 o rechazo |
| R-C6 Reserva sin consumir en 24 h se libera [SUPUESTO] | — |

**Sin doble asignación:** Inventario es el único escritor de reservas; selección, reserva y descuento ocurren en una transacción local y las reservas sobre un mismo lote se atienden una a la vez. Por eso la reserva es síncrona (ADR-004). El despacho a Flota pasa por un **Circuit Breaker**: si Flota falla, el pedido queda en "Despacho solicitado" y se reintenta sin duplicar (ADR-006). Diagrama de secuencia: [Flujo C — secuencia](../diagramas/flujo-c-secuencia.svg). Telemetría: [secuencia de telemetría](../diagramas/telemetria-secuencia.svg).

### 4.4 Estados

Pedido, Reserva y Orden de compra tienen diagrama de estados con transición, evento, guarda y dueño: [Estados](../arquitectura/estados.md). Ejemplo, la Reserva:

![Estados de la reserva](../diagramas/estados-reserva.svg)

### 4.5 Matriz de interacciones (resumen)

La matriz completa tiene **28 interacciones**, cada una ligada a una flecha del C4 y a un paso de un flujo, sin endpoints ni formatos de mensaje: [Matriz de interacciones](../interacciones/matriz.md). Tipo: C = comando, Q = consulta, H = hecho.

| ID | Origen → destino | Propósito | Tipo | Respuesta | Si el destino falla |
|---|---|---|---|---|---|
| I-01 | Capa de aplicación → Inventario | Registrar recepción | C | Inmediata | Reintento con el mismo identificador, sin duplicar |
| I-02 | Inventario → Catálogo | Validar SKU y ubicación | Q | Inmediata | No se registra; se informa |
| I-03 | Inventario → Broker | Publicar "Saldo cambiado" | H | Eventual | Queda en el Outbox |
| I-04 | Broker → Proyección | Actualizar indicadores | H | Eventual | La vista muestra su antigüedad |
| I-06 | Broker → Reposición | Avisar cambio de saldo | H | Eventual | Se procesa al recuperarse |
| I-10 | Capa de aplicación → Reposición | Aprobar o rechazar sugerencia | C | Inmediata | No se aprueba nada |
| I-11 | Reposición → Inventario | Leer disponible autorizado | Q | Inmediata | La aprobación queda pendiente |
| I-15 | Fulfillment → Inventario | Solicitar reserva FEFO | C | Inmediata | El pedido queda Creado y se reintenta |
| I-18 | Fulfillment → Inventario | Consumir reserva y registrar salida | C | Inmediata | Reintento idempotente |
| I-19 | Fulfillment → Flota | Solicitar despacho | C | Inmediata | Circuit Breaker; "Despacho solicitado" |
| I-23 | Broker → Fulfillment | Avisar "Despacho completado" | H | Eventual | El pedido espera el hecho |
| I-25 | AMR → Gateway de telemetría | Reportar posición | H | Eventual | Última posición; "sin señal" a los 30 s |

<!-- pagebreak -->

## 5. Requisitos de calidad

Se escribieron **23 escenarios** verificables (fuente, estímulo, entorno, artefacto, respuesta y medida), al menos 3 por atributo, todos sobre una carga de referencia: 60 usuarios concurrentes, 200 pedidos/h en pico normal, 300 recepciones/día y 20 mensajes/s de telemetría [SUPUESTO]. Detalle con justificación de cada umbral: [Requisitos de calidad](../calidad/requisitos.md) · [Seguridad](../calidad/seguridad.md).

| ID | Atributo | Requisito medible |
|---|---|---|
| QS-SEG-01 | Seguridad | 100 % de aprobaciones de compra sin rol aprobador rechazadas y auditadas |
| QS-SEG-02 | Seguridad | 100 % de ajustes de stock con motivo, actor, cantidad anterior y nueva |
| QS-SEG-03 | Seguridad | 0 órdenes > USD 2.000 aprobadas por quien las sugirió |
| QS-SEG-04 | Seguridad | 0 reservas aceptadas de un componente sin identidad verificada |
| QS-DIS-01 | Disponibilidad | Si cae el broker: 0 hechos perdidos; 100 % publicados ≤ 2 min tras recuperarse |
| QS-DIS-02 | Disponibilidad | Inventario ≥ 99,5 % mensual en horario operativo |
| QS-DIS-03 | Disponibilidad | Circuit Breaker abre tras 5 fallos o ≥ 50 % en 30 s; 0 pedidos perdidos |
| QS-DIS-04 | Disponibilidad | AMR sin telemetría marcado "sin señal" en ≤ 30 s, con su última posición |
| QS-REN-01 | Rendimiento | Consulta de existencias p95 < 300 ms; p99 < 800 ms |
| QS-REN-02 | Rendimiento | Reserva FEFO p95 < 800 ms; p99 < 1,5 s con 200 pedidos/h |
| QS-REN-03 | Rendimiento | 95 % de las recepciones visibles en el dashboard en < 5 s; 99 % en < 15 s |
| QS-REN-04 | Rendimiento | 95 % de alertas y sugerencias en < 60 s desde el cambio de saldo |
| QS-ESC-01 | Escalabilidad | Más consumidores de telemetría si hay > 1.000 mensajes pendientes por > 1 min |
| QS-ESC-02 | Escalabilidad | Con 600 pedidos/h se escalan solo Fulfillment y la reserva; reserva p95 < 1,2 s |
| QS-ESC-03 | Escalabilidad | 150 usuarios: dashboard p95 < 2 s y 0 consultas a la base de Inventario |
| QS-ESC-04 | Escalabilidad | Rotación de 12 meses en < 60 s sin tocar bases operativas |
| QS-CON-01 | Consistencia | 0 sobre-asignaciones: reservado nunca supera el saldo del lote |
| QS-CON-02 | Consistencia | Hecho duplicado: 0 sugerencias duplicadas, 0 saldos contados dos veces |
| QS-CON-03 | Consistencia | El dashboard muestra "actualizado hace N s"; aviso si N > 15 s |
| QS-MAN-01 | Mantenibilidad | Nueva política de reposición: 0 cambios en el flujo de sugerencia |
| QS-MAN-02 | Mantenibilidad | Nuevo transportista: 0 cambios en el dominio de Flota y en Fulfillment |
| QS-MAN-03 | Mantenibilidad | Cambio de esquema interno: 0 cambios en otras capacidades |
| QS-MAN-04 | Mantenibilidad | Cualquier persona encuentra quién escribe un dato en < 5 min |

**Consistencia.** Transacción local: recepción (movimiento + saldo + Outbox), reserva, consumo de reserva, ajuste y aprobación con orden de compra. Eventual: alertas, sugerencias, dashboard, estado "Despachado", telemetría y analítica.

**Seguridad.** Hay 8 roles con una matriz rol × operación y controles para las operaciones sensibles. El ajuste exige motivo, y si supera 50 unidades, un segundo supervisor. La compra aplica separación de funciones. Solo el administrador asigna roles. Entre componentes la comunicación es autenticada y los secretos están fuera del repositorio.

## 6. Patrones de software

Se usan 8 patrones, cada uno ubicado en un componente del C4 y con su ADR; Observer y Command también se pueden ver funcionando en el prototipo. El informe completo explica cómo funciona cada patrón aquí y qué alternativa se descartó: [Informe de patrones](../patrones/informe.md).

| Patrón | Problema | Ubicación | Beneficio | Costo y límite |
|---|---|---|---|---|
| Puertos y adaptadores (ADR-001) | El dominio quedaría atado a la base y a las integraciones | Todas las capacidades; detallado en el C4 nivel 3 de Inventario | Separar en microservicios solo cambia adaptadores | Más interfaces; no vale la pena en módulos casi sin lógica |
| Outbox + idempotencia (ADR-003) | Cambio de saldo y aviso podrían quedar separados | Inventario → broker → Reposición, proyección, Lakehouse | 0 hechos perdidos aunque caiga el broker | Un relay más; consumidores deben deduplicar; no sirve si se necesita respuesta inmediata |
| CQRS / proyección (ADR-005) | El dashboard cargaría las bases operativas | Proyección entre broker y capa de aplicación | Lectura escalable; el dashboard nunca es fuente | Consistencia eventual; no se usa para decidir |
| State (HA-10) | Transiciones inválidas de pedido, reserva y orden | Fulfillment, Inventario, Reposición | Reglas de transición en un solo lugar | Una clase por estado; no coordina estados entre capacidades |
| Strategy (ADR-007) | FEFO y reposición cambian por decisión de negocio | AsignadorLotes (Inventario), CalculadoraReposicion (Reposición) | Nueva política = nueva clase | Hay que documentar qué política aplica a cada categoría |
| Circuit Breaker + reintento (ADR-006) | Flota o transportistas lentos bloquean pedidos | Fulfillment → Flota; Flota → transportistas | La bodega sigue reservando y preparando | Pedidos demorados con el circuito abierto; solo reintentos idempotentes |
| Observer (ADR-003, ADR-005) | Inventario tendría que llamar a cada capacidad interesada en sus cambios | Broker: Inventario, Reposición, Fulfillment y Flota publican; Reposición, Fulfillment, proyección y Lakehouse se suscriben | Agregar un consumidor no cambia al publicador | Recorrido más difícil de seguir; no sirve si se necesita respuesta inmediata |
| Command (ADR-002, ADR-005) | Permisos, auditoría e idempotencia repetidos en cada acción | Capa de aplicación: despachador de comandos hacia la capacidad dueña | Seguridad y auditoría en un solo lugar; nueva acción = nuevo comando | Una clase por comando; las consultas no son comandos |

## 7. Principios SOLID

La evidencia está en un diagrama de clases y en pseudocódigo: [Evidencia SOLID](../patrones/solid.md).

![Diagrama de clases SOLID](../diagramas/solid-clases.svg)

| Principio | Dónde se ve | Cambio futuro que facilita |
|---|---|---|
| S — Responsabilidad única | CalculadoraReposicion (Reposición) separada de ServicioMovimientos (Inventario); se comunican por "Saldo cambiado" | Cambiar la fórmula de compras sin revalidar el Flujo A |
| O — Abierto/cerrado | AsignadorLotes usa PoliticaSeleccionLote; CalculadoraReposicion usa PoliticaReposicion | Agregar FIFO o una política estacional creando una clase nueva |
| L — Sustitución de Liskov | AdaptadorTransportistaA, B y AdaptadorPlataformaAMR cumplen el mismo contrato (idempotente, estados normalizados) | Cambiar de transportista sin tocar Flota ni Fulfillment |
| I — Segregación de interfaces | ConsultaExistencias, ReservaStock, AjusteStock y RegistroMovimientos en vez de una interfaz general | Fulfillment solo conoce ReservaStock; el ajuste queda protegido |
| D — Inversión de dependencias | ServicioReservas depende de RepositorioLotes y PublicadorEventos, no de la base ni del broker | Cambiar base o broker, o separar Inventario, sin tocar el dominio |

```text
interfaz PoliticaSeleccionLote:
    seleccionar(lotes, cantidad, fechaEntrega) -> asignaciones

PoliticaFEFO.seleccionar(lotes, cantidad, fechaEntrega):
    elegibles = lotes no vencidos y con vencimiento > fechaEntrega
    ordenar elegibles por vencimiento, luego por fecha de recepción
    tomar de cada lote hasta completar la cantidad

ServicioReservas(repositorio: RepositorioLotes, publicador: PublicadorEventos, asignador: AsignadorLotes)
ServicioReservas.reservar(solicitud):
    en una transacción local:
        lotes = repositorio.lotesDe(solicitud.sku)
        asignaciones = asignador.asignar(lotes, solicitud)
        repositorio.guardarReserva(asignaciones)
        publicador.registrar("Stock reservado")
// Agregar PoliticaFIFO no modifica ServicioReservas (O); el servicio no conoce la base ni el broker (D).
```

<!-- pagebreak -->

## 8. Decisiones de arquitectura (ADR)

Cada ADR tiene contexto, al menos dos opciones, decisión y consecuencias positivas y negativas: [Carpeta de ADR](../adr).

| ADR | Decisión | Consecuencia negativa aceptada |
|---|---|---|
| [ADR-001](../adr/ADR-001-monolito-modular.md) | Monolito modular con límites por capacidad | Un error grave en un módulo afecta todo el despliegue; el núcleo escala como un todo |
| [ADR-002](../adr/ADR-002-datos-por-servicio.md) | Cada capacidad es dueña de sus datos | Datos repetidos en proyección y Lakehouse; consistencia eventual entre capacidades |
| [ADR-003](../adr/ADR-003-outbox.md) | Outbox transaccional y consumidores idempotentes | Consumidores deben recordar qué hechos procesaron; segundos de retraso |
| [ADR-004](../adr/ADR-004-reserva-sincrona-fefo.md) | Reserva síncrona; FEFO dentro de Inventario | Sin Inventario no se reserva; el acceso por lote puede ser cuello de botella |
| [ADR-005](../adr/ADR-005-cqrs-dashboard.md) | Dashboard sobre proyección de lectura | 95 % de cambios visibles en < 5 s, no al instante; la proyección debe poder reconstruirse |
| [ADR-006](../adr/ADR-006-circuit-breaker.md) | Circuit Breaker y reintento idempotente hacia Flota | Umbrales a ajustar con datos reales; despachos retrasados con el circuito abierto |
| [ADR-007](../adr/ADR-007-strategy-politicas.md) | Strategy para FEFO y reposición | Más piezas que entender; hay que registrar la política de cada categoría |
| [ADR-008](../adr/ADR-008-degradacion.md) | Operación degradada si cae el broker o la telemetría | Datos atrasados durante la falla; el Outbox crece mientras el broker está caído |
| [ADR-009](../adr/ADR-009-versionamiento.md) | Política de versionamiento de artefactos | Cada cambio exige actualizar encabezado, historial y CHANGELOG |

## 9. Versionamiento y control de cambios

Política definida en [ADR-009](../adr/ADR-009-versionamiento.md):

1. **Diagramas como código.** La fuente `.puml` y su exportación `.svg` están juntas en [docs/diagramas](../diagramas); no se exporta sin actualizar la fuente.
2. **Versión por artefacto MAYOR.MENOR.** MAYOR cuando cambian límites, datos o flujos; MENOR cuando se corrige o aclara.
3. **Encabezado y tabla de historial** en cada artefacto: historia, rol responsable, elaboración, versión y fecha.
4. **ADR inmutables:** Propuesto → Aceptado → Reemplazado por ADR-N.
5. **Commits trazables:** cada commit cita la historia (por ejemplo, `HA-07: C4 contexto y contenedores`).
6. **Una etiqueta y una rama por sprint** (`sprint-1` a `sprint-4`), registradas en el [CHANGELOG](../../CHANGELOG.md). Los cambios se hacen en una rama de trabajo por historia (`ha-NN/descripcion`) y se unen a `main` con merge: [ramas](https://github.com/mattias220318-tech/smart-inventory-diseno-sistemas/branches).

| Etiqueta | Sprint | Contenido |
|---|---|---|
| [diseno-v0.1](https://github.com/mattias220318-tech/smart-inventory-diseno-sistemas/tree/diseno-v0.1) | S1 | Visión, backlog, riesgos, límites candidatos |
| [diseno-v0.2](https://github.com/mattias220318-tech/smart-inventory-diseno-sistemas/tree/diseno-v0.2) | S2 | C4, datos, flujos A, B y C, estados, ADR-001 a 005 |
| [diseno-v0.3](https://github.com/mattias220318-tech/smart-inventory-diseno-sistemas/tree/diseno-v0.3) | S3 | Interacciones, calidad, patrones, SOLID, seguridad, ADR-006 a 008 |
| [diseno-v1.0](https://github.com/mattias220318-tech/smart-inventory-diseno-sistemas/releases/tag/diseno-v1.0) | S4 | Dashboard, trazabilidad, revisión integral, informe |
| [diseno-v1.1](https://github.com/mattias220318-tech/smart-inventory-diseno-sistemas/tree/diseno-v1.1) | S4 | Este informe resumido (cambio editorial, versión MENOR) |

Ejemplo de evolución: la ficha del Flujo C pasó de 0.1 (24 nov, regla FEFO y caminos alternos) a 1.0 (27 nov, se agregan los flujos A y B con el mismo formato). El historial de commits muestra cada paso: [historial](https://github.com/mattias220318-tech/smart-inventory-diseno-sistemas/commits/main).

## 10. Trazabilidad

Cada historia se vincula con su flujo, sus componentes, sus ADR, sus requisitos de calidad y sus diagramas. No hay historias sin requisito ni sin diagrama. La revisión integral encontró 7 inconsistencias y las corrigió: [Matriz de trazabilidad](../trazabilidad/matriz.md) · [Revisión integral](../trazabilidad/revision-integral.md).

| Historia | Flujo | ADR | Requisitos | Diagramas |
|---|---|---|---|---|
| HU-02 Recepción | A | 002, 003, 008 | QS-REN-03, QS-DIS-01 | flujo-a, c4-componentes-inventario |
| HU-03 Existencias | A | 002 | QS-REN-01 | c4-componentes-inventario |
| HU-05/06 Alerta y sugerencia | B | 003, 005, 007 | QS-REN-04, QS-CON-02, QS-MAN-01 | flujo-b, solid-clases |
| HU-07 Aprobar compra | B | 002, 005 | QS-SEG-01, QS-SEG-03, QS-CON-03 | flujo-b-secuencia, estados-orden-compra |
| HU-08 Reserva FEFO | C | 004, 007 | QS-REN-02, QS-CON-01 | flujo-c, estados-reserva |
| HU-10 Despacho | C | 006 | QS-DIS-03, QS-MAN-02 | flujo-c, c4-componentes-fulfillment |
| HU-11 Telemetría | Telemetría | 001, 008 | QS-DIS-04, QS-ESC-01 | telemetria-secuencia |
| HU-12/13 Dashboard | A, B, C | 005, 008 | QS-REN-03, QS-ESC-03 | c4-contenedores, plantas |
| HU-15 Roles y permisos | Transversal | 002 | QS-SEG-01 a 04 | c4-contexto |

<!-- pagebreak -->

## 11. Propuesta visual del dashboard

El dashboard es una **vista de consulta** sobre la proyección de lectura: no es dueño de ningún dato y cada botón envía la acción a la capacidad dueña. Ambas vistas comparten la barra superior con el sello "actualizado hace N s", los indicadores y la barra de alertas. Los datos son ilustrativos. Detalle: [Dashboard](../dashboard/dashboard.md).

| Indicador | Fuente | Actualización |
|---|---|---|
| Stock disponible vs reservado | Inventario | Por evento; 95 % en < 5 s |
| SKU bajo mínimo | Reposición | Por evento |
| Lotes por vencer en 30 días | Inventario | Diario + por evento |
| Pedidos por estado | Fulfillment | Por evento |
| Ocupación de muelles y AMR activos | Flota | Por evento / cada 2 s |

Si un dato supera **15 s** sin actualizarse, el sello cambia a advertencia. La alerta "SKU bajo mínimo" lleva al detalle de la sugerencia; el botón Aprobar solo aparece a quien tiene el rol.

### Planta interna

![Planta interna](../dashboard/planta-interna.png)

La usan el supervisor de bodega, los preparadores y el coordinador. Permite decidir qué lote sacar primero (color por cercanía al vencimiento), dónde ubicar una recepción y qué AMR está libre o sin señal. La alimentan los saldos por ubicación y lote (Inventario) y las posiciones de AMR (Flota).

### Planta externa

![Planta externa](../dashboard/planta-externa.png)

La usan el coordinador de despacho y el jefe de patio. Permite decidir a qué muelle enviar cada camión, qué camiones esperan demasiado y qué despachos están en riesgo. La alimentan muelles, citas y telemetría de camiones (Flota) y estados del pedido (Fulfillment).

### Prototipo navegable

Para ver el diseño funcionando hay un prototipo web: [https://mattias220318-tech.github.io/smart-inventory-diseno-sistemas/prototipo/](https://mattias220318-tech.github.io/smart-inventory-diseno-sistemas/prototipo/). Cada capacidad es un módulo con sus propios datos. Las acciones del usuario son comandos que un despachador (Command) verifica por rol, audita y entrega a la capacidad dueña; los hechos viajan por un broker en memoria a sus suscriptores (Observer), y un mapa animado muestra cada mensaje. Permite recorrer los flujos A, B y C con usuarios de distintos roles, hacer transferencias y ajustes con segundo supervisor, avanzar el reloj para que venzan reservas y lotes, ver la analítica del Lakehouse y simular la caída del broker, hechos duplicados y la caída de Flota (Circuit Breaker). Los datos son de ejemplo y no se conecta a servicios reales. Código: [prototipo](../../prototipo/index.html).

![Prototipo navegable](../../prototipo/captura-dashboard.png)

## 12. Presentación final y contribuciones

La presentación recorre **recepción → actualización de stock → alerta → reposición**, más la reserva FEFO, en 15 minutos: [Guion de presentación](guion-presentacion.md).

| Bloque | Presenta |
|---|---|
| Problema, visión y MVP; Flujo B | Briana Palacios (Product Owner) |
| Límites, C4 y ADR | Sebastián Granja (Líder de arquitectura) |
| Flujo A, estados, gestión de sprints | Ramsés Díaz (Scrum Master) |
| Flujo C, calidad, patrones y SOLID | Mattias Carvajal (Equipo de diseño) |
| Dashboard, datos y versionamiento | José Rosero (Equipo de diseño) |

**Supuestos por validar con operaciones:** límite de aprobación de USD 2.000, demanda promedio de 4 semanas, expiración de reservas a 24 h, umbral de ajuste de 50 unidades y la carga de referencia.

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 1.0 | 2026-11-27 | Informe con todos los artefactos completos (86 páginas) | HA-21 |
| 1.1 | 2026-11-27 | Informe resumido con enlaces al repositorio | HA-21 |
