# ADR-009 — Política de versionamiento de diagramas, ADR y modelos de proceso

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | José Rosero, con Ramsés Díaz (control del proyecto) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HA-18, HA-19 |
| Diagramas afectados | Todos |

## Contexto

El enunciado pide versionar diagramas, ADR y modelos de proceso con un historial claro de cambios y decisiones, y vincular cada cambio a una historia. Sin una política, los diagramas se exportan sin actualizar la fuente y nadie sabe qué versión es la vigente.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. Documentos sueltos en una carpeta compartida con fecha en el nombre | Fácil | Sin historial confiable; versiones duplicadas |
| B. Repositorio git con diagramas como código, versión por artefacto y etiquetas por sprint | Historial completo, diferencias legibles, trazabilidad por commit | Requiere disciplina en los mensajes de commit |

## Decisión

Opción B, con estas reglas:

1. **Diagramas como código.** La fuente es el `.puml` en `docs/diagramas/`; la exportación `.svg` tiene el mismo nombre. Un diagrama no se exporta sin actualizar su fuente.
2. **Versión por artefacto MAYOR.MENOR.** MAYOR cambia cuando cambian límites, propiedad de datos o flujos; MENOR cuando se corrige o aclara.
3. **Encabezado obligatorio** en cada artefacto: historia, rol responsable, quién lo elaboró, revisión, versión y fecha. Al final, una **tabla de historial** (versión, fecha, cambio, historia).
4. **ADR inmutables.** Estados: Propuesto → Aceptado → Reemplazado por ADR-N. Un ADR aceptado no se borra ni se reescribe: se reemplaza por otro.
5. **Commits trazables.** Cada commit cita el ID de la historia (ej. `HA-07: agrega C4 contenedores`) y, si cambia una decisión, el ADR.
6. **Etiqueta por sprint.** El paquete completo se etiqueta al cierre de cada sprint: `diseno-v0.1`, `diseno-v0.2`, `diseno-v0.3`, `diseno-v1.0`, y se registra en el [CHANGELOG](../../CHANGELOG.md).
7. **Fuera de alcance.** El flujo de ramas, CI/CD y releases del software corresponde a Desarrollo de Software Moderno.

## Ejemplos del proyecto

**Fichas de flujos (`docs/arquitectura/flujos.md`)**

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Ficha del Flujo C con regla FEFO y caminos alternos | HU-08 a HU-10 |
| 1.0 | 2026-11-27 | Se agregan las fichas de los flujos A y B y la telemetría; encabezado común | HU-02, HU-05 a HU-07, HU-11 |

**C4 de componentes de Inventario (`docs/diagramas/c4-componentes-inventario.puml`)**

| Versión | Fecha | Cambio | Historia / ADR |
|---|---|---|---|
| 0.1 | 2026-11-24 | Puertos de entrada separados, Strategy y State ubicados | HA-08, ADR-004, ADR-007 |
| 1.0 | 2026-11-27 | Nombres alineados con el glosario y con el C4 nivel 2 | HA-20 |

El detalle de cada cambio está en el historial de commits del repositorio y en el [CHANGELOG](../../CHANGELOG.md).

## Consecuencias

- **Positivas:** el historial del repositorio muestra la evolución de cada artefacto; cualquier diagrama se puede rastrear hasta su historia y su decisión.
- **Negativas:** cada cambio exige actualizar encabezado, historial y CHANGELOG.
