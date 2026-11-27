# Sprint 3 — Interacciones, calidad, patrones y SOLID

| Campo | Valor |
|---|---|
| Fechas | Plan: 15–28 dic 2026 · Ejecución: comprimida, 27 nov 2026 |
| Objetivo | Matriz de interacciones, requisitos de calidad verificables, patrones, SOLID, seguridad y ADR-006 a 008 |
| Versión del incremento | diseno-v0.3 |

## Planning

| ID | Historia | Puntos | Rol responsable | Artefacto |
|---|---|---|---|---|
| HA-12 | Matriz de interacciones | 5 | José Rosero | [matriz.md](../../interacciones/matriz.md) |
| HA-13 | Requisitos de calidad | 5 | Mattias Carvajal | [requisitos.md](../../calidad/requisitos.md) |
| HA-14 | Informe de patrones | 5 | Mattias Carvajal | [informe.md](../../patrones/informe.md) |
| HA-15 | Evidencia SOLID | 3 | Mattias Carvajal / José Rosero | [solid.md](../../patrones/solid.md) |
| HA-16 | ADR-006 a 008 | 3 | Sebastián Granja | [docs/adr](../../adr/) |
| HA-17 | Refinamiento HU-12 a 14 | 2 | Briana Palacios / José Rosero | [backlog.md](../../backlog/backlog.md) |
| HU-11 | Telemetría de flota | 5 | Ramsés Díaz | [flujos.md](../../arquitectura/flujos.md#hu-11--telemetría-de-flota) |
| HU-15 | Roles y permisos | 5 | Mattias Carvajal | [seguridad.md](../../calidad/seguridad.md) |

## Review

| Elemento | Criterios cumplidos | Observación |
|---|---|---|
| Matriz de interacciones | Sí | 28 interacciones; cada una corresponde a una flecha del C4 y a un paso de un flujo |
| Requisitos de calidad | Sí | 23 escenarios con número, unidad, percentil y carga de referencia |
| Patrones | Sí | 6 patrones con costos y límites |
| SOLID | Sí | 5 principios con diagrama de clases, pseudocódigo y cambio futuro |
| Seguridad | Sí | 8 roles, matriz de permisos, separación de funciones |
| ADR-006 a 008 | Sí | Circuit Breaker, Strategy, degradación |

## Retrospectiva

| Mantener | Mejorar | Probar |
|---|---|---|
| Vincular cada requisito a historias y ADR | Los umbrales dependen de una carga supuesta | Revisar umbrales con datos reales en la primera operación |
| Ubicar cada patrón en un componente del C4 | — | Lista de verificación de consistencia en la revisión integral |
