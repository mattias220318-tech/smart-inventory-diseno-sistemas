# Revisión integral del paquete de diseño

| Campo | Valor |
|---|---|
| Historia | HA-20 |
| Roles responsables | Sebastián Granja con Mattias Carvajal |
| Elaborado por | Mattias Carvajal |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Revisión de consistencia de todo el paquete antes de la versión diseno-v1.0. Además de revisar los documentos, **todos los diagramas se compilaron con PlantUML 1.2026.10 sin errores** y se exportaron a SVG.

## 1. Lista de verificación

| Verificación | Resultado |
|---|---|
| Mismos nombres en C4, flujos, matriz de interacciones, propiedad de datos y glosario | Cumple (glosario del README como fuente única) |
| Cada dato tiene un solo escritor | Cumple (25 datos en [propiedad-datos.md](../arquitectura/propiedad-datos.md)) |
| Ningún diagrama muestra a un servicio escribiendo datos de otro | Cumple: Reposición solo lee a Inventario; Flota publica y Fulfillment cambia el pedido; el dashboard no escribe |
| Cada flecha del C4 nivel 2 está justificada (propósito y tipo) | Cumple |
| Cada interacción de la matriz corresponde a una flecha del C4 y a un paso de un flujo | Cumple (28 de 28) |
| Cada ADR está referenciado por al menos un diagrama | Cumple (ADR-009 es una política de proceso) |
| Cada patrón aparece en un componente del C4 y en un ADR | Cumple (ver tabla 2) |
| Cada requisito de calidad está vinculado a una historia | Cumple (23 de 23) |
| Cada historia tiene requisito de calidad y diagrama | Cumple tras la corrección H-06 |
| Sin endpoints, HTTP, payloads, esquemas de mensajes, CI/CD ni pruebas | Cumple |

## 2. Patrones en el C4

| Patrón | Componente C4 | ADR |
|---|---|---|
| P1 Puertos y adaptadores | C4 nivel 3 de Inventario y Fulfillment | ADR-001 |
| P2 Outbox + idempotencia | AdaptadorOutbox + Relay (Inventario, Fulfillment); broker | ADR-003 |
| P3 CQRS / proyección | Proyección de lectura (C4 nivel 2) | ADR-005 |
| P4 State | ServicioReservas (Inventario), ServicioPedidos (Fulfillment); estados de la orden en Reposición | Vinculado a HA-10 |
| P5 Strategy | AsignadorLotes (Inventario); CalculadoraReposicion (Reposición) | ADR-007 |
| P6 Circuit Breaker | AdaptadorFlota + Circuit Breaker (Fulfillment) | ADR-006 |
| P7 Observer | Broker de eventos (C4 nivel 2): publicadores y suscriptores | ADR-003, ADR-005 |
| P8 Command | Capa de aplicación / BFF (C4 nivel 2): despachador de comandos | ADR-002, ADR-005 |

## 3. Hallazgos y correcciones

| ID | Hallazgo | Corrección | Artefacto |
|---|---|---|---|
| H-01 | La velocidad del sprint 2 sumaba 74 puntos; la suma real de sus historias es 66 | Corregido a 66 (total 150) | [sprints/README.md](../sprints/README.md) |
| H-02 | El registro del sprint 2 decía 24 datos; la matriz tiene 25 | Corregido a 25 | [sprint-2.md](../sprints/sprint-2/sprint-2.md) |
| H-03 | En la secuencia del Flujo B, el mensaje "Aprobar" precedía también al camino de rechazo | Renombrado a "Aprobar o rechazar sugerencia" | [flujo-b-secuencia](../diagramas/flujo-b-secuencia.puml) |
| H-04 | En la secuencia del Flujo A no quedaba claro que una recepción duplicada termina el flujo | Nota agregada en el fragmento opt | [flujo-a-secuencia](../diagramas/flujo-a-secuencia.puml) |
| H-05 | En la maqueta externa, la leyenda y el rótulo del patio se superponían con los camiones | Reubicados | [planta-externa.svg](../dashboard/planta-externa.svg) |
| H-06 | HU-14 (analítica) no tenía requisito de calidad propio | Agregado QS-ESC-04 | [requisitos.md](../calidad/requisitos.md) |
| H-07 | Los encabezados de la versión 0.1 nombraban revisores que no hicieron la revisión | Encabezados cambiados a "rol responsable / elaborado por / revisión integral" | Artefactos de calidad, patrones y analítica |

## 4. Pendientes conocidos

- Las reglas marcadas [SUPUESTO] (límite de USD 2.000, demanda promedio de 4 semanas, expiración de reservas a 24 h, umbral de ajustes y carga de referencia) deben validarse con un interesado de operaciones usando las preguntas de [vision.md](../vision/vision.md) §5.
