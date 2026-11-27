# ADR-008 — Comportamiento degradado si cae el broker o la telemetría

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HU-02, HU-11, HU-12 |
| Diagramas afectados | flujo-a-secuencia, telemetria-secuencia |

## Contexto

El enunciado pide definir el comportamiento si cae el broker, una dependencia de otro servicio o la telemetría. Sin una decisión explícita, cada componente reaccionaría distinto.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. Detener las operaciones mientras haya una dependencia caída | Nunca hay datos desactualizados | La bodega se detiene por fallas que no son del núcleo |
| B. Seguir operando y aceptar degradación controlada, visible para el usuario | La operación continúa | Hay que mostrar claramente qué dato está atrasado |

## Decisión

Opción B, con estas reglas:

| Falla | Comportamiento |
|---|---|
| Cae el broker | Inventario, Reposición y Fulfillment siguen registrando; los hechos se acumulan en el Outbox y se publican al volver (≤ 2 min). El dashboard muestra la antigüedad de cada dato. |
| Cae Flota o un transportista | Circuit Breaker (ADR-006); pedidos en "Despacho solicitado". |
| Cae la telemetría | Flota y el dashboard usan la última posición conocida con su hora; tras 30 s sin datos se marca "sin señal". |
| Cae la proyección | El dashboard muestra la última vista disponible con aviso; las acciones siguen funcionando porque van a la capacidad dueña. |
| Cae Inventario | No se pueden registrar recepciones ni reservas; es el componente con disponibilidad objetivo más alta (99,5 %, QS-DIS-02). |

## Consecuencias

- **Positivas:** la bodega sigue operando ante la mayoría de las fallas; ningún hecho se pierde.
- **Negativas:** los usuarios ven datos atrasados durante la falla; el Outbox y las colas crecen mientras el broker está caído.
