# Revisión integral — parte de calidad, patrones y SOLID

| Campo | Valor |
|---|---|
| Historia | HA-20 |
| Autor | Mattias Carvajal (con Sebastián Granja) |
| Versión | 0.1 (plantilla; se completa en el Sprint 4) |
| Fecha | 2026-11-24 |

Lista de verificación para el Sprint 4. Cada fila se marca con el artefacto que la cumple o con la corrección pendiente.

## 1. Cada patrón aparece en el C4 y en un ADR

| Patrón | Componente C4 donde aparece | ADR | ¿Cumple? | Corrección |
|---|---|---|---|---|
| P1 Puertos y adaptadores | C4 nivel 3 Inventario y Fulfillment | ADR-001 | [ ] | |
| P2 Outbox + idempotencia | AdaptadorOutbox + Relay (Inventario); broker | ADR-003 | [ ] | |
| P3 CQRS / proyección | Proyección de lectura (C4 nivel 2) | ADR-005 | [ ] | |
| P4 State | Reserva (Inventario), Pedido (Fulfillment), Orden de compra (Reposición) | HA-10 | [ ] | |
| P5 Strategy | AsignadorLotes, CalculadoraReposicion | ADR-007 | [ ] | |
| P6 Circuit Breaker | Adaptador Fulfillment → Flota | ADR-006 | [ ] | |

## 2. Cada requisito de calidad está vinculado a una historia

| Requisitos | Historias / ADR | ¿Cumple? |
|---|---|---|
| QS-SEG-01 a 04 | HU-04, HU-07, HU-08, HU-15 | [ ] |
| QS-DIS-01 a 04 | HU-02, HU-08, HU-10, HU-11, ADR-003, ADR-006, ADR-008 | [ ] |
| QS-REN-01 a 04 | HU-02, HU-03, HU-05, HU-06, HU-08, HU-12 | [ ] |
| QS-ESC-01 a 03 | HU-08, HU-09, HU-11, HU-12 | [ ] |
| QS-CON-01 a 03 | HU-05 a HU-08, HU-12 | [ ] |
| QS-MAN-01 a 04 | HU-06, HU-10, ADR-002, ADR-007 | [ ] |

## 3. Consistencia de nombres

- [ ] Los nombres de `solid-clases.puml` y `c4-componentes-inventario.puml` coinciden con el glosario del README.
- [ ] Los participantes de `flujo-c-secuencia.puml` coinciden con el C4 nivel 2.
- [ ] Los estados de P4 coinciden con los diagramas de estado de Ramsés.
- [ ] Los umbrales del dashboard (José) son los de QS-REN-03 y QS-CON-03.

## 4. Reglas de diseño

- [ ] Ningún diagrama de mi parte muestra a un servicio escribiendo datos de otro.
- [ ] Ningún artefacto de mi parte incluye endpoints, HTTP, payloads ni esquemas de mensajes.
- [ ] Todo [SUPUESTO] quedó validado o convertido en decisión.
