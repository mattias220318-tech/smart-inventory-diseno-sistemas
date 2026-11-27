# ADR-003 — Outbox transaccional y consumidores idempotentes

| Campo | Valor |
|---|---|
| Estado | Aceptado |
| Fecha | 2026-11-27 |
| Rol responsable | Sebastián Granja (Líder de arquitectura) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Historias relacionadas | HU-02, HU-05, HU-12, HU-14 |
| Diagramas afectados | flujo-a-secuencia, c4-componentes-inventario, c4-componentes-fulfillment |

## Contexto

Inventario debe guardar un movimiento y avisar a Reposición, a la proyección y al Lakehouse. Si guarda y luego publica, una caída entre ambos pasos deja un cambio de saldo que nadie conoce, o un aviso de algo que no se guardó.

## Opciones consideradas

| Opción | A favor | En contra |
|---|---|---|
| A. Guardar y luego publicar al broker | Simple | Puede perder o inventar hechos ante una caída |
| B. Transacción distribuida entre base y broker | Atomicidad | Compleja, lenta; Inventario depende de que el broker esté arriba |
| C. Outbox: guardar el hecho en una tabla de la misma base, en la misma transacción, y publicarlo con un relay | Atómico con la base local; Inventario no depende del broker | Componente extra (relay); el hecho puede publicarse más de una vez |

## Decisión

Opción C. Movimiento, saldo y hecho se guardan en una sola transacción local; un relay publica los pendientes. Cada hecho lleva un identificador único y **todos los consumidores son idempotentes**: si reciben un hecho repetido, lo ignoran.

## Consecuencias

- **Positivas:** 0 hechos perdidos aunque caiga el broker (QS-DIS-01); Inventario sigue operando sin broker.
- **Negativas:** los consumidores deben recordar qué hechos procesaron; los hechos llegan con unos segundos de retraso; hay que vigilar que el Outbox no crezca sin publicarse.
