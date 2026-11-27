# Registro de riesgos

| Campo | Valor |
|---|---|
| Historia | HA-05 |
| Roles responsables | Ramsés Díaz (Scrum Master) con Mattias Carvajal (riesgos técnicos) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Exposición = probabilidad × impacto (escala 1 a 5). Estado al cierre de cada sprint: A = abierto, M = mitigado, C = cerrado, O = ocurrió.

| ID | Riesgo | Categoría | P | I | Exp. | Mitigación | Dueño (rol) | S1 | S2 | S3 | S4 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| R-01 | Dueño ambiguo de la reserva (Inventario o Fulfillment) | Arquitectura | 4 | 4 | 16 | Decidir en ADR-004: la reserva y FEFO viven en Inventario | Sebastián Granja | A | C | C | C |
| R-02 | El dashboard se usa como fuente de verdad | Arquitectura | 3 | 4 | 12 | CQRS con aviso de antigüedad (ADR-005); las acciones van a la capacidad dueña | Sebastián Granja | A | M | M | C |
| R-03 | Cae el broker y se pierden hechos | Arquitectura | 3 | 4 | 12 | Outbox transaccional y reenvío (ADR-003, ADR-008) | Sebastián Granja | A | M | M | C |
| R-04 | Nombres inconsistentes entre diagramas | Arquitectura | 4 | 3 | 12 | Glosario único en el README; revisión integral HA-20 | José Rosero | A | M | M | C |
| R-05 | Un ADR pendiente bloquea los diagramas | Calendario | 3 | 3 | 9 | Decidir ADR-001 a 005 en la primera semana del sprint 2 | Sebastián Granja | A | C | C | C |
| R-06 | Baja disponibilidad por feriados de diciembre y fin de año | Calendario | 4 | 4 | 16 | Adelantar trabajo y comprimir sprints antes de los feriados | Ramsés Díaz | A | O | O | C |
| R-07 | El alcance deriva hacia APIs o código (fuera de la materia) | Alcance | 3 | 3 | 9 | Sección "fuera de alcance" del contexto común; revisión en cada review | Briana Palacios | A | M | M | C |
| R-08 | Entrega tardía o retiro de un integrante | Equipo | 4 | 4 | 16 | Redistribuir tareas; prompts por integrante con dependencias explícitas | Ramsés Díaz | O | O | O | C |
| RT-01 | Dos reservas simultáneas asignan el mismo lote | Arquitectura | 3 | 5 | 15 | Inventario único escritor; asignación y descuento en una transacción (ADR-004) | Mattias Carvajal | A | M | C | C |
| RT-02 | Eventos duplicados o fuera de orden generan sugerencias repetidas | Arquitectura | 4 | 3 | 12 | Consumidores idempotentes (ADR-003, QS-CON-02) | Mattias Carvajal | A | M | C | C |
| RT-03 | Transportista o Flota inestable bloquea los pedidos | Arquitectura | 3 | 3 | 9 | Circuit Breaker y reintento idempotente (ADR-006) | Mattias Carvajal | A | A | C | C |
| RT-04 | La telemetría de alta frecuencia satura a los consumidores | Arquitectura | 3 | 3 | 9 | Gateway separado y consumidor escalable (QS-ESC-01) | Ramsés Díaz | A | A | C | C |

**Riesgos que ocurrieron:**
- **R-08.** Joshua Rivadeneira se retiró del grupo y su trabajo se redistribuyó.
- **R-06.** Para entregar a tiempo, los sprints 2 a 4 se comprimieron.

Ver [registro de sprints](README.md).
