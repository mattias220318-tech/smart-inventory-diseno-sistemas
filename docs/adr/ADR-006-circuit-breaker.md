# ADR-006 — Circuit Breaker y reintento idempotente hacia Flota y transportistas

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HU-10 |
| Diagramas afectados | flujo-c-secuencia, flujo-c-actividad, c4-componentes-fulfillment |

## Contexto

Flota depende de transportistas externos y de la plataforma AMR, que pueden fallar o responder lento. Si Fulfillment espera indefinidamente, se acumulan pedidos y la lentitud se contagia al resto de la bodega.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. Llamada directa sin protección | Simple | Una dependencia lenta bloquea a Fulfillment |
| B. Reintentos ilimitados | El despacho termina saliendo | Multiplica la carga sobre una dependencia que ya falla; puede duplicar despachos |
| C. Circuit Breaker con reintentos limitados e idempotentes | Aísla la falla; no duplica | Hay que definir umbrales; los pedidos esperan mientras el circuito está abierto |

## Decisión

Opción C. El circuito se abre tras 5 fallos seguidos o ≥ 50 % de fallos en 30 s; con el circuito abierto, el pedido queda en "Despacho solicitado" y se reintenta después con el mismo identificador de solicitud. Los adaptadores de transportistas aplican el mismo criterio.

## Consecuencias

- **Positivas:** reserva y preparación siguen funcionando aunque Flota falle; 0 pedidos perdidos ni despachos duplicados (QS-DIS-03).
- **Negativas:** los umbrales deben ajustarse con datos reales; mientras el circuito está abierto los despachos se retrasan.
