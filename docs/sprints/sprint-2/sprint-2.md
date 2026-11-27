# Sprint 2 — Arquitectura base y flujos

| Campo | Valor |
|---|---|
| Fechas | Plan: 1–14 dic 2026 · Ejecución: comprimida, 24–27 nov 2026 |
| Objetivo | C4 niveles 1-3, propiedad de datos, flujos A, B y C, estados y primeros ADR |
| Versión del incremento | diseno-v0.2 |

## Planning

| ID | Historia | Puntos | Rol responsable | Artefacto |
|---|---|---|---|---|
| HA-07 | C4 nivel 1-2 | 5 | Sebastián Granja | [c4-contexto](../../diagramas/c4-contexto.svg), [c4-contenedores](../../diagramas/c4-contenedores.svg) |
| HA-08 | C4 nivel 3 | 5 | Sebastián Granja / Mattias Carvajal | [Inventario](../../diagramas/c4-componentes-inventario.svg), [Fulfillment](../../diagramas/c4-componentes-fulfillment.svg) |
| HA-09 | Propiedad de datos | 3 | José Rosero | [propiedad-datos.md](../../arquitectura/propiedad-datos.md) |
| HA-10 | Diagramas de estado | 3 | Ramsés Díaz | [estados.md](../../arquitectura/estados.md) |
| HA-11 | ADR-001 a 005 | 5 | Sebastián Granja | [docs/adr](../../adr/) |
| HU-01, 03, 04 | Catálogo, consulta, transferencias y ajustes | 9 | Briana Palacios | [backlog.md](../../backlog/backlog.md) |
| HU-02 | Flujo A — recepción | 5 | Ramsés Díaz | [flujos.md](../../arquitectura/flujos.md#flujo-a--recepción-y-actualización-de-existencias) |
| HU-05, 06, 07 | Flujo B — reposición | 13 | Briana Palacios | [flujos.md](../../arquitectura/flujos.md#flujo-b--riesgo-de-agotamiento-y-reposición) |
| HU-08, 09, 10 | Flujo C — reserva, FEFO y despacho | 18 | Mattias Carvajal | [flujos.md](../../arquitectura/flujos.md#flujo-c--reserva-fefo-y-despacho) |

## Review

| Elemento | Criterios cumplidos | Observación |
|---|---|---|
| C4 nivel 1-2 | Sí | Cada flecha con propósito y tipo; ninguna flecha a la base de otro servicio |
| C4 nivel 3 | Sí | Puertos de entrada separados; Strategy y State ubicados |
| Propiedad de datos | Sí | 25 datos, cada uno con un único escritor |
| Flujos A, B y C | Sí | Mismo formato; participantes iguales al C4 nivel 2; 16 caminos alternos en total |
| Estados | Sí | 3 entidades con tabla transición, evento, guarda y dueño |
| ADR-001 a 005 | Sí | Con al menos 2 opciones y consecuencias negativas |

**Cambio de arquitectura derivado:** se fijó que Flota publica "Despacho completado" y Fulfillment cambia el estado del pedido (antes estaba ambiguo). Registrado en [limites.md](../../arquitectura/limites.md), sección "Responsabilidades disputadas".

## Retrospectiva

| Mantener | Mejorar | Probar |
|---|---|---|
| Formato común de flujos (actividad, secuencia y ficha) | El sprint concentró demasiado trabajo en poco tiempo | Validar diagramas compilándolos antes de subirlos |
| Diagramas como código (PlantUML) | Reglas de negocio con [SUPUESTO] pendientes de validar con operaciones | Lista de preguntas para operaciones en la visión |
