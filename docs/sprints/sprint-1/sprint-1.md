# Sprint 1 — Visión, backlog y límites

| Campo | Valor |
|---|---|
| Fechas | Plan: 17–30 nov 2026 · Ejecución: 17–24 nov 2026 |
| Objetivo | Entender el negocio, priorizar el backlog y proponer límites candidatos de servicios |
| Versión del incremento | diseno-v0.1 |

## Planning

| ID | Historia | Puntos | Rol responsable | Artefacto |
|---|---|---|---|---|
| HA-01 | Visión | 2 | Briana Palacios | [vision.md](../../vision/vision.md) |
| HA-02 | MVP y épicas | 3 | Briana Palacios | [mvp.md](../../vision/mvp.md) |
| HA-03 | Backlog | 5 | Briana Palacios | [backlog.md](../../backlog/backlog.md) |
| HA-04 | Mapa de capacidades y límites | 5 | Sebastián Granja (apoyo: Mattias Carvajal) | [limites.md](../../arquitectura/limites.md), [aportes-mattias.md](aportes-mattias.md) |
| HA-05 | Riesgos | 2 | Ramsés Díaz (apoyo: Mattias Carvajal) | [riesgos.md](../riesgos.md) |
| HA-06 | Repositorio y tablero | 2 | José Rosero / Ramsés Díaz | [README](../../../README.md), [tablero.md](../tablero.md) |

**Riesgos del sprint:** R-04 (nombres inconsistentes) y R-08 (disponibilidad del equipo).

## Hechos del sprint

- 17 nov: se publica el enunciado del Deber 2.
- 19 nov: el equipo acuerda la división de roles y un contexto común con un prompt por integrante (Joshua Rivadeneira se retira; su trabajo se redistribuye).
- 24 nov: primeros aportes de diseño (límites, riesgos técnicos).

## Review

| ID | Criterios cumplidos | Observación |
|---|---|---|
| HA-01 | Sí | Visión con plantilla de Moore, 6 dolores, 11 interesados, 4 métricas |
| HA-02 | Sí | MVP alineado con los límites de servicio |
| HA-03 | Sí | 15 HU con 3 a 5 criterios Dado/Cuando/Entonces y 21 HA |
| HA-04 | Sí | 7 capacidades justificadas con 4 criterios |
| HA-05 | Sí | 12 riesgos (8 del proyecto y 4 técnicos) |
| HA-06 | Sí | Estructura de carpetas, README con glosario, tablero |

## Retrospectiva

| Mantener | Mejorar | Probar |
|---|---|---|
| Contexto común con decisiones fijas y un prompt por integrante | La disponibilidad del equipo: un integrante se retiró | Dailies asíncronas con hora límite |
| Usar los mismos IDs (HU, HA, ADR) en todo | Fijar los nombres de los componentes antes de dibujar | Glosario único en el README como fuente de nombres |

| Acción | Responsable (rol) | Verificación en S2 |
|---|---|---|
| Decidir ADR-001 a 005 al inicio del sprint 2 | Líder de arquitectura | Los ADR existen antes de los diagramas de secuencia |
| Usar el glosario en todos los diagramas | Equipo de diseño | Revisión de nombres en el review del sprint 2 |
