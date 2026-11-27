# Requisitos de calidad

| Campo | Valor |
|---|---|
| Historia | HA-13 |
| Rol responsable | Mattias Carvajal |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |
| Método | Escenarios de atributo de calidad (ATAM, SEI) |

Cada requisito es un escenario verificable: **fuente → estímulo → entorno → artefacto → respuesta → medida**. Todos los umbrales usan la carga normal definida abajo.

## 1. Carga normal de referencia

| Variable | Carga normal | Pico (×3) | Justificación |
|---|---|---|---|
| Bodegas | 1 | 1 | Alcance del MVP. |
| SKU activos | 2.000 | 2.000 | Bodega de distribución mediana. |
| Lotes con saldo | 15.000 | 15.000 | ~7 lotes vivos por SKU. |
| Usuarios concurrentes | 60 | 150 | 3 turnos, ~20 personas por turno más supervisión. |
| Pedidos por día | 1.200 (pico horario 200/h) | 600/h | Temporada alta (diciembre). |
| Recepciones por día | 300 | 900 | ~20 camiones de proveedor con 15 líneas. |
| Reportes de telemetría | 40 AMR cada 2 s = 20 mensajes/s | 60 mensajes/s | Frecuencia típica de posición para robots de bodega. |
| Horario operativo | 06:00–22:00, lunes a sábado (416 h/mes) | — | Dos turnos y medio. |

[SUPUESTO] Valores de referencia del equipo; el PO puede ajustarlos y los umbrales se recalculan.

## 2. Escenarios

### Seguridad

| ID | Fuente | Estímulo | Entorno | Artefacto | Respuesta | Medida de respuesta | Justificación del umbral | HU / ADR |
|---|---|---|---|---|---|---|---|---|
| QS-SEG-01 | Usuario sin rol aprobador | Intenta aprobar una orden de compra | Operación normal | Reposición | Rechaza y registra el intento en auditoría | 100 % de intentos rechazados y auditados | Una sola aprobación indebida compromete dinero. | HU-07, HU-15 |
| QS-SEG-02 | Supervisor de bodega | Ajusta stock de un lote | Operación normal | Inventario | Exige motivo y guarda quién, cuándo, lote, cantidad anterior y nueva | 100 % de ajustes con motivo y registro; 0 ajustes sin auditoría | El ajuste es la principal vía de ocultar pérdidas. | HU-04, HU-15 |
| QS-SEG-03 | Planificador | Aprueba su propia sugerencia por más de USD 2.000 | Operación normal | Reposición | Bloquea la aprobación y pide un aprobador distinto | 0 órdenes > USD 2.000 aprobadas por quien las sugirió | Separación de funciones estándar en compras. | HU-07, HU-15 |
| QS-SEG-04 | Componente sin identidad válida | Intenta solicitar una reserva a Inventario | Operación normal | Inventario | Rechaza la interacción | 0 interacciones aceptadas sin identidad de servicio verificada | La reserva cambia stock; solo Fulfillment puede pedirla. | HU-08, ADR-002 |

### Disponibilidad

| ID | Fuente | Estímulo | Entorno | Artefacto | Respuesta | Medida de respuesta | Justificación del umbral | HU / ADR |
|---|---|---|---|---|---|---|---|---|
| QS-DIS-01 | Infraestructura | El broker deja de estar disponible | Horario operativo, carga normal | Inventario + Outbox | Inventario sigue registrando recepciones y reservas; los hechos se acumulan en el Outbox y se publican al volver el broker | 0 hechos perdidos; 100 % publicados en ≤ 2 min tras la recuperación | El stock no puede depender del broker (ADR-003). 2 min equivale a ~7 pedidos en pico normal. | HU-02, ADR-003, ADR-008 |
| QS-DIS-02 | Usuarios | Usan Inventario durante el mes | Horario operativo | Inventario | El servicio responde | Disponibilidad ≥ 99,5 % mensual en horario operativo (máx. ~2 h 5 min de caída en 416 h) | Sin Inventario no hay recepción ni reserva; 99,9 % sería caro para un MVP. | HU-02, HU-08 |
| QS-DIS-03 | Flota o transportista | No responde o responde con error | Pico de despachos | Fulfillment (Circuit Breaker) | El circuito se abre; los pedidos quedan en "Despacho solicitado" y se reintentan sin duplicar | Circuito abierto tras 5 fallos seguidos o ≥ 50 % de fallos en 30 s; 0 pedidos perdidos; reserva y preparación siguen funcionando | Una dependencia lenta no debe frenar la bodega. | HU-10, ADR-006 |
| QS-DIS-04 | AMR | La telemetría se interrumpe | Operación normal | Flota + proyección | El dashboard muestra la última posición conocida con su hora y marca "sin señal" | Marca "sin señal" en ≤ 30 s sin reportes; última posición siempre visible | 30 s = 15 reportes perdidos; antes sería ruido por cortes breves de red. | HU-11, ADR-008 |

### Rendimiento

| ID | Fuente | Estímulo | Entorno | Artefacto | Respuesta | Medida de respuesta | Justificación del umbral | HU / ADR |
|---|---|---|---|---|---|---|---|---|
| QS-REN-01 | Operador o planificador | Consulta existencias de un SKU por ubicación y lote | Carga normal (60 usuarios) | Inventario (ConsultaExistencias) | Devuelve saldos y lotes | p95 < 300 ms; p99 < 800 ms | Se consulta con el producto en la mano; > 0,3 s se percibe como espera. | HU-03 |
| QS-REN-02 | Fulfillment | Solicita una reserva FEFO | Pico normal 200 pedidos/h | Inventario (ReservaStock) | Confirma, reserva parcial o rechaza | p95 < 800 ms; p99 < 1,5 s | Es síncrona (ADR-004): incluye selección FEFO y transacción. | HU-08, ADR-004 |
| QS-REN-03 | Operador de recepción | Registra una recepción | Carga normal | Inventario → broker → proyección | El dashboard refleja el nuevo saldo | 95 % en < 5 s; 99 % en < 15 s | Ejemplo del enunciado; 5 s es imperceptible para un supervisor. | HU-02, HU-12, ADR-005 |
| QS-REN-04 | Inventario | Publica un cambio de saldo que deja un SKU bajo el mínimo | Carga normal | Reposición | Genera la alerta y la sugerencia | 95 % en < 60 s | La compra se decide en horas; un minuto basta. | HU-05, HU-06 |

### Escalabilidad

| ID | Fuente | Estímulo | Entorno | Artefacto | Respuesta | Medida de respuesta | Justificación del umbral | HU / ADR |
|---|---|---|---|---|---|---|---|---|
| QS-ESC-01 | Flota de AMR | La telemetría sube a 60 mensajes/s | Pico | Gateway y consumidor de telemetría | Se agregan instancias del consumidor sin tocar otras capacidades | Señal de escalado: > 1.000 mensajes pendientes por > 1 min. Retraso de posición en el dashboard p95 < 5 s | Telemetría es el flujo de mayor volumen; por eso Flota es candidata a separarse (HA-04). | HU-11, ADR-001 |
| QS-ESC-02 | Clientes | Los pedidos suben a 600/h | Temporada alta | Fulfillment e Inventario | Se escalan solo Fulfillment y la ruta de reserva de Inventario | Reserva p95 < 1,2 s; Catálogo y Reposición sin cambios de capacidad | Diciembre triplica pedidos; no se debe escalar todo el sistema. | HU-08, HU-09 |
| QS-ESC-03 | Usuarios del dashboard | Pasan de 60 a 150 concurrentes | Pico | Proyección de lectura | Se agregan réplicas de la proyección | Carga del dashboard p95 < 2 s; 0 consultas del dashboard llegan a la base de Inventario | CQRS existe para que leer no afecte a escribir (ADR-005). | HU-12, ADR-005 |
| QS-ESC-04 | Analista | Ejecuta el cálculo de rotación de 12 meses de movimientos | Horario operativo, carga normal | Lakehouse | El cálculo corre solo sobre el Lakehouse | 0 consultas a bases operativas; reserva p95 sigue < 800 ms durante el cálculo; resultado en < 60 s | La analítica no debe frenar la operación (ADR-002). | HU-14, ADR-002 |

### Consistencia

| ID | Fuente | Estímulo | Entorno | Artefacto | Respuesta | Medida de respuesta | Justificación del umbral | HU / ADR |
|---|---|---|---|---|---|---|---|---|
| QS-CON-01 | Dos pedidos | Piden el último stock del mismo lote al mismo tiempo | Pico | Inventario | Solo uno obtiene esas unidades; el otro recibe el siguiente lote FEFO o reserva parcial | 0 sobre-asignaciones (reservado nunca > saldo del lote) | Prometer stock inexistente rompe la promesa al cliente. | HU-08, ADR-004 |
| QS-CON-02 | Broker | Entrega dos veces el mismo hecho "Saldo cambiado" | Recuperación tras falla | Reposición y proyección | El segundo se ignora | 0 sugerencias duplicadas; 0 saldos contados dos veces en la proyección | Outbox garantiza "al menos una vez"; el consumidor debe ser idempotente. | HU-05, HU-06, ADR-003 |
| QS-CON-03 | Planificador | Aprueba una sugerencia viendo un saldo del dashboard | Operación normal | Reposición + proyección | Reposición recalcula con el saldo autorizado antes de crear la orden | El dashboard muestra "actualizado hace N s" siempre; si N > 15 s, aviso visible | El dashboard es eventual; las decisiones usan la fuente autorizada. | HU-07, HU-12, ADR-005 |

### Mantenibilidad

| ID | Fuente | Estímulo | Entorno | Artefacto | Respuesta | Medida de respuesta | Justificación del umbral | HU / ADR |
|---|---|---|---|---|---|---|---|---|
| QS-MAN-01 | Negocio | Pide una nueva política de reposición (p. ej. estacional) | Evolución | Reposición | Se agrega una implementación de PoliticaReposicion | 0 cambios en el flujo de sugerencia ni en otras capacidades; 1 ADR nuevo como máximo | Demuestra Strategy y O de SOLID (ADR-007). | HU-06, ADR-007 |
| QS-MAN-02 | Negocio | Se contrata un nuevo transportista | Evolución | Flota | Se agrega un AdaptadorTransportista | 0 cambios en el dominio de Flota y en Fulfillment | Demuestra Adapter y L de SOLID. | HU-10, ADR-006 |
| QS-MAN-03 | Equipo de una capacidad | Cambia su esquema interno de datos | Evolución | Cualquier capacidad | Las demás no se enteran | 0 cambios en otras capacidades (se referencian solo por identificador) | Es la prueba de que cada servicio es dueño de sus datos (ADR-002). | ADR-002, HA-09 |
| QS-MAN-04 | Integrante nuevo | Necesita saber quién escribe un dato | Revisión de diseño | C4 + matriz de propiedad de datos | Lo encuentra sin preguntar | Responde en < 5 min para cualquier dato de la matriz | Criterio de calidad de Sebastián: un lector externo debe poder decirlo. | HA-09, HA-12 |

## 3. Tabla de consistencia

| Operación | Tipo | Por qué |
|---|---|---|
| Registrar recepción (movimiento + saldo + evento en Outbox) | Transacción local | El saldo y su historial deben cuadrar siempre; el evento no puede quedar separado del cambio. |
| Reservar stock con FEFO | Transacción local, respuesta síncrona | Evita sobre-asignar; Fulfillment necesita la respuesta para seguir. |
| Consumir reserva y registrar salida | Transacción local | Reserva y saldo físico deben cambiar juntos. |
| Ajuste de stock con auditoría | Transacción local | El ajuste sin auditoría no es aceptable. |
| Aprobar sugerencia y crear orden de compra | Transacción local en Reposición | La aprobación y la orden son un mismo hecho. |
| Detectar bajo mínimo y generar sugerencia | Eventual | Reposición reacciona al hecho de Inventario; un minuto es aceptable. |
| Actualizar el dashboard | Eventual | Es una proyección (CQRS) con aviso de antigüedad. |
| Cambiar el pedido a Despachado | Eventual | Depende del hecho que publica Flota. |
| Telemetría y posición de AMR | Eventual | Alta frecuencia; se acepta mostrar la última posición conocida. |
| Analítica e indicadores históricos | Eventual (minutos a horas) | Lakehouse para análisis, no para operar. |

## Lista de verificación

- [x] Carga normal definida y usada en todos los umbrales.
- [x] 6 atributos con al menos 3 escenarios cada uno (23 en total).
- [x] Cada escenario con número, unidad, percentil o porcentaje y condición.
- [x] Cada umbral justificado y vinculado a historias o ADR.
- [x] Tabla de consistencia.
- [x] Escenarios de disponibilidad alineados con ADR-006 y ADR-008.
- [x] QS-REN-03 y QS-CON-03 usados como umbrales en [dashboard.md](../dashboard/dashboard.md).

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Primera versión | HA-13 |
| 1.0 | 2026-11-27 | Encabezado común, nombres alineados con el glosario y el C4 nivel 2 | HA-20 |
