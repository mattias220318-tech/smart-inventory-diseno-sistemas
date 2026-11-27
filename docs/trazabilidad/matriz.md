# Matriz de trazabilidad

| Campo | Valor |
|---|---|
| Historia | HA-19 |
| Roles responsables | Briana Palacios con Sebastián Granja |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Cada historia se vincula con su flujo, los componentes del C4, las decisiones (ADR), los requisitos de calidad, los diagramas y la versión del paquete en que quedó terminada. **No hay historias sin requisito de calidad ni sin diagrama**: la única que no tenía requisito (HU-14) se corrigió en la revisión integral con QS-ESC-04.

| Historia | Épica | Flujo | Componentes C4 | ADR | Requisitos de calidad | Diagramas | Versión |
|---|---|---|---|---|---|---|---|
| HU-01 Catálogo y ubicaciones | E1 | A (validación) | Catálogo, Base Catálogo | ADR-001, ADR-002 | QS-MAN-03 | c4-contenedores, entidades-por-capacidad | diseno-v0.2 |
| HU-02 Registrar recepción | E2 | A | Inventario (RegistroMovimientos, ServicioRecepcion, AdaptadorOutbox), Catálogo, broker | ADR-002, ADR-003, ADR-008 | QS-REN-03, QS-DIS-01, QS-DIS-02 | flujo-a-actividad, flujo-a-secuencia, c4-componentes-inventario | diseno-v0.2 |
| HU-03 Consultar existencias | E2 | A | Inventario (ConsultaExistencias, ServicioConsulta) | ADR-002 | QS-REN-01 | c4-componentes-inventario | diseno-v0.2 |
| HU-04 Transferencias y ajustes | E2 | — | Inventario (AjusteStock, ServicioAjustes) | ADR-002 | QS-SEG-02 | c4-componentes-inventario, solid-clases | diseno-v0.2 |
| HU-05 Alerta bajo mínimo | E3 | B | Reposición, broker, proyección | ADR-003, ADR-005 | QS-REN-04, QS-CON-02 | flujo-b-actividad, flujo-b-secuencia | diseno-v0.2 |
| HU-06 Sugerencia de reposición | E3 | B | Reposición (CalculadoraReposicion, PoliticaReposicion) | ADR-007 | QS-REN-04, QS-MAN-01 | flujo-b-actividad, solid-clases, estados-orden-compra | diseno-v0.2 |
| HU-07 Aprobar y generar orden | E3 | B | Capa de aplicación, Reposición, Inventario (consulta) | ADR-002, ADR-005 | QS-SEG-01, QS-SEG-03, QS-CON-03 | flujo-b-secuencia, estados-orden-compra | diseno-v0.2 |
| HU-08 Reservar stock con FEFO | E4 | C | Fulfillment (PuertoReserva), Inventario (ReservaStock, AsignadorLotes) | ADR-004, ADR-007 | QS-REN-02, QS-CON-01, QS-SEG-04 | flujo-c-actividad, flujo-c-secuencia, estados-reserva, c4-componentes-inventario | diseno-v0.2 |
| HU-09 Tarea de preparación | E4 | C | Fulfillment (ServicioPreparacion), Inventario | ADR-004 | QS-ESC-02 | flujo-c-secuencia, estados-pedido, c4-componentes-fulfillment | diseno-v0.2 |
| HU-10 Solicitar despacho | E5 | C | Fulfillment (AdaptadorFlota + Circuit Breaker), Flota, transportistas | ADR-006 | QS-DIS-03, QS-MAN-02 | flujo-c-actividad, flujo-c-secuencia, c4-componentes-fulfillment | diseno-v0.2 |
| HU-11 Telemetría de flota | E5 | Telemetría | Gateway de telemetría, Flota, proyección | ADR-001, ADR-008 | QS-DIS-04, QS-ESC-01 | telemetria-secuencia | diseno-v0.3 |
| HU-12 Dashboard | E6 | A, B, C | Aplicación web, capa de aplicación, proyección de lectura | ADR-005 | QS-REN-03, QS-CON-03, QS-ESC-03 | c4-contenedores, planta-interna, planta-externa | diseno-v1.0 |
| HU-13 Planta interna y externa | E6 | C, telemetría | Proyección de lectura, Flota | ADR-005, ADR-008 | QS-DIS-04, QS-REN-03 | planta-interna, planta-externa | diseno-v1.0 |
| HU-14 Analítica histórica | E7 | A (histórico) | Broker, Lakehouse | ADR-002, ADR-003 | QS-ESC-04 | c4-contenedores | diseno-v1.0 |
| HU-15 Roles y permisos | E7 | Transversal | Proveedor de identidad, capa de aplicación, cada capacidad | ADR-002 | QS-SEG-01 a QS-SEG-04 | c4-contexto, c4-contenedores | diseno-v0.3 |

## Decisiones → historias

| ADR | Historias que lo usan | Diagramas que lo muestran |
|---|---|---|
| ADR-001 | HU-01, HU-11 | c4-contenedores, mapa-contextos |
| ADR-002 | HU-01 a HU-04, HU-07, HU-14, HU-15 | c4-contenedores, entidades-por-capacidad |
| ADR-003 | HU-02, HU-05, HU-14 | flujo-a-secuencia, c4-componentes-inventario |
| ADR-004 | HU-08, HU-09 | flujo-c-secuencia, estados-reserva |
| ADR-005 | HU-05, HU-07, HU-12, HU-13 | c4-contenedores, flujo-b-secuencia |
| ADR-006 | HU-10 | flujo-c-actividad, c4-componentes-fulfillment |
| ADR-007 | HU-06, HU-08 | c4-componentes-inventario, solid-clases |
| ADR-008 | HU-02, HU-11, HU-13 | flujo-a-secuencia, telemetria-secuencia |
| ADR-009 | Todas (versionamiento) | — |

Cada ADR está referenciado por al menos un diagrama (excepto ADR-009, que es una política de proceso).
