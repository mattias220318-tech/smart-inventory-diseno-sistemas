# CHANGELOG

Historial del paquete de diseño. Cada versión corresponde a una etiqueta del repositorio ([ADR-009](docs/adr/ADR-009-versionamiento.md)).

## Rama main (después de diseno-v1.1) — 2026-11-27

- HA-14: informe de patrones 1.1 con P7 Observer y P8 Command; tabla del informe, diapositiva de patrones y revisión integral actualizadas.
- HU-12 a HU-15: prototipo 2.0 con despachador de comandos, suscriptores visibles, mapa de arquitectura animado, usuarios por rol, transferencias y ajustes con segundo supervisor, reloj simulado (vencimiento de reservas y lotes), analítica del Lakehouse y planta con AMR en movimiento.

- HA-18: una rama por sprint (`sprint-1` a `sprint-4`) en el estado de cada incremento; convención de ramas de trabajo `ha-NN/descripcion` unidas a `main` con merge; README e informe actualizados.

- HA-21: presentación final de 22 diapositivas (PowerPoint y PDF) con diagramas, maquetas, autores y notas del orador; guion de presentación 1.1 ajustado a las diapositivas.
- HU-12, HU-13: prototipo navegable del diseño en `prototipo/` (un módulo por capacidad, broker en memoria, proyección, fallas simuladas y recorrido automático), publicado con GitHub Pages.
- Informe actualizado (23 páginas) con el enlace al prototipo; encabezados de autoría unificados.

## diseno-v1.1 — 2026-11-27 · Sprint 4 (cambio editorial)

- HA-21: informe resumido de 22 páginas (antes 86) con enlaces a cada artefacto del repositorio; se agrega la versión PDF y la fuente `docs/informe/informe.md`.
- HA-15: diagrama de clases SOLID en disposición vertical para que sea legible en el informe (solid-clases 1.1).
- La versión completa de 86 páginas sigue disponible en la etiqueta diseno-v1.0.

## diseno-v1.0 — 2026-11-27 · Sprint 4

- HU-12, HU-13: dashboard con indicadores, alertas, tiempos de actualización, navegación y maquetas de planta interna y externa.
- HU-14: analítica (hechos del Lakehouse e indicadores con fórmula).
- HA-18: ADR-009, política de versionamiento.
- HA-19: matriz de trazabilidad.
- HA-20: revisión integral con 7 hallazgos corregidos; QS-ESC-04 agregado.
- HA-21: informe final en Word y guion de presentación.

## diseno-v0.3 — 2026-11-27 · Sprint 3

- HA-12: matriz de 28 interacciones y diagrama numerado.
- HA-13: requisitos de calidad versión 1.0 (escenarios ATAM, carga de referencia, tabla de consistencia).
- HA-14: informe de 6 patrones versión 1.0.
- HA-15: evidencia SOLID versión 1.0 con diagrama de clases.
- HA-16: ADR-006 Circuit Breaker, ADR-007 Strategy y ADR-008 degradación.
- HA-17: criterios refinados de HU-12 a HU-14.
- HU-11: secuencia de telemetría.
- HU-15: seguridad versión 1.0.

## diseno-v0.2 — 2026-11-27 · Sprint 2

- HA-07: C4 contexto y contenedores con tecnologías justificadas.
- HA-08: C4 componentes de Fulfillment; C4 componentes de Inventario versión 1.0.
- HA-09: propiedad de datos (25 datos) y entidades por capacidad.
- HA-10: estados de Pedido, Reserva y Orden de compra.
- HA-11: ADR-001 a ADR-005.
- HU-02: Flujo A (actividad, secuencia, ficha).
- HU-05 a HU-07: Flujo B (actividad, secuencia, ficha y reglas).
- HU-08 a HU-10: Flujo C versión 1.0.

## diseno-v0.1 — 2026-11-27 · Sprint 1

- HA-06: estructura del repositorio, README con glosario, tablero y plantillas de ceremonias.
- Aportes iniciales del 2026-11-24 (versión 0.1): revisión de límites y riesgos técnicos, C4 componentes de Inventario, Flujo C, requisitos de calidad, seguridad, patrones, SOLID y analítica.
- HA-01, HA-02: visión y MVP con épicas.
- HA-03: backlog con 15 historias y 21 habilitadoras.
- HA-04: mapa de capacidades, límites y mapa de contextos.
- HA-05: registro de riesgos.
