# Guion de presentación (15 minutos)

| Campo | Valor |
|---|---|
| Historia | HA-21 |
| Rol responsable | Ramsés Díaz (Scrum Master) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Recorrido vertical: **recepción → actualización de stock → alerta → reposición**, más la reserva con FEFO.

| Minuto | Tema | Presenta (rol) | Qué mostrar |
|---|---|---|---|
| 0:00–1:30 | Problema, visión y MVP | Briana Palacios (PO) | Dolores D1–D6, declaración de visión, tabla dentro/fuera del MVP |
| 1:30–4:00 | Límites y C4 | Sebastián Granja (arquitectura) | C4 contexto y contenedores; por qué monolito modular (ADR-001); una base por capacidad (ADR-002) |
| 4:00–6:00 | Flujo A — recepción | Ramsés Díaz (SM) | Secuencia del Flujo A: transacción local + Outbox; qué pasa si cae el broker |
| 6:00–8:00 | Flujo B — alerta y reposición | Briana Palacios (PO) | Reglas R-B1 a R-B7; aprobación con límite de monto; navegación desde la alerta |
| 8:00–10:00 | Flujo C — reserva FEFO y despacho | Mattias Carvajal (diseño) | Regla FEFO con ejemplo; cómo se evita la doble asignación; Circuit Breaker |
| 10:00–12:00 | Calidad, patrones y SOLID | Mattias Carvajal (diseño) | 3 escenarios de calidad con número; 6 patrones; un ejemplo de SOLID (Strategy → O) |
| 12:00–14:00 | Dashboard, datos y versionamiento | José Rosero (diseño) | Plantas interna y externa; aviso de antigüedad; ADR-009 y etiquetas del repositorio |
| 14:00–15:00 | Gestión del proyecto y cierre | Ramsés Díaz (SM) | Calendario de sprints, velocidad, riesgos que ocurrieron y lecciones |

**Diapositiva de autores:** equipo y roles como en el [README](../../README.md#equipo).
