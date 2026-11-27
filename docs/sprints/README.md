# Gestión del proyecto — registro de sprints

| Campo | Valor |
|---|---|
| Rol responsable | Ramsés Díaz (Scrum Master) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

## Equipo y roles

| Integrante | Rol asignado | Responsabilidades |
|---|---|---|
| Briana Palacios | Product Owner | Visión, MVP, backlog priorizado, criterios de aceptación, Flujo B |
| Ramsés Díaz | Scrum Master | Tablero, ceremonias, bloqueos, actas y métricas; Flujo A, estados, telemetría, informe final |
| Sebastián Granja | Líder de arquitectura | Límites de servicios, C4, propiedad de datos, ADR |
| Mattias Carvajal | Equipo de diseño | Requisitos de calidad, patrones, SOLID, seguridad, Flujo C, analítica |
| José Rosero | Equipo de diseño | Repositorio, propiedad de datos, matriz de interacciones, versionamiento, dashboard |

Joshua Rivadeneira formó parte de la división inicial y se retiró del grupo; su trabajo (flujos UML y matriz de interacciones) se redistribuyó (riesgo R-08).

**Elaboración de los artefactos:** el plan y los roles se acordaron en equipo. Los artefactos fueron redactados por Mattias Carvajal con asistencia de IA (Claude), siguiendo los roles y el contexto común del equipo.

## Calendario

| Sprint | Plan original | Ejecución real | Objetivo | Versión |
|---|---|---|---|---|
| S1 | 17–30 nov 2026 | 17–24 nov 2026 | Visión, MVP, backlog, riesgos y límites candidatos | diseno-v0.1 |
| S2 | 1–14 dic 2026 | Comprimido, 24–27 nov 2026 | C4, propiedad de datos, flujos A, B y C, estados, ADR-001 a 005 | diseno-v0.2 |
| S3 | 15–28 dic 2026 | Comprimido, 27 nov 2026 | Interacciones, calidad, patrones, SOLID, seguridad, ADR-006 a 008 | diseno-v0.3 |
| S4 | 29 dic 2026 – 11 ene 2027 | Comprimido, 27 nov 2026 | Trazabilidad, dashboard, versionamiento, revisión integral, informe | diseno-v1.0 |

Los sprints 2 a 4 se comprimieron para cumplir la fecha de entrega y por la disponibilidad del equipo (riesgos R-06 y R-08). Cada incremento quedó como una versión etiquetada en el repositorio.

## Velocidad (puntos de diseño)

| Sprint | Planificado | Completado | Elementos |
|---|---|---|---|
| S1 | 19 | 19 | HA-01 a HA-06 |
| S2 | 66 | 66 | HU-01 a HU-10, HA-07 a HA-11 |
| S3 | 33 | 33 | HU-11, HU-15, HA-12 a HA-17 |
| S4 | 32 | 32 | HU-12 a HU-14, HA-18 a HA-21 |
| **Total** | **150** | **150** | 15 HU + 21 HA |

El sprint 2 es el más cargado porque concentra el diseño de los tres flujos de negocio.

## Registros por sprint

- [Sprint 1](sprint-1/sprint-1.md)
- [Sprint 2](sprint-2/sprint-2.md)
- [Sprint 3](sprint-3/sprint-3.md)
- [Sprint 4](sprint-4/sprint-4.md)

Plantillas de ceremonias: [planning](plantillas/planning.md) · [daily](plantillas/daily.md) · [review](plantillas/review.md) · [retro](plantillas/retro.md) · [ADR](plantillas/adr.md). Tablero: [tablero.md](tablero.md). Riesgos: [riesgos.md](riesgos.md).
