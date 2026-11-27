# Secciones del informe final — Mattias Carvajal

| Campo | Valor |
|---|---|
| Historia | HA-21 (aporte) |
| Autor | Mattias Carvajal |
| Revisor | Ramsés Díaz (arma el informe) |
| Versión | 0.1 (borrador; se actualiza en el Sprint 4) |
| Fecha | 2026-11-24 |

Texto listo para que Ramsés lo pegue en el informe Word/PDF.

---

## Requisitos de calidad

Los requisitos de calidad de Smart Inventory se escribieron como escenarios de atributo de calidad, siguiendo el método ATAM del SEI: cada uno indica la fuente, el estímulo, el entorno, el artefacto afectado, la respuesta esperada y una medida verificable. Todos los umbrales se calcularon sobre una carga normal de referencia: una bodega con 2.000 SKU activos, 60 usuarios concurrentes, 1.200 pedidos diarios con un pico de 200 por hora, 300 recepciones diarias y 40 AMR que reportan su posición cada 2 segundos.

Se definieron 22 escenarios para seis atributos. En **rendimiento**, la consulta de existencias responde en menos de 300 ms en el percentil 95 y la reserva con FEFO en menos de 800 ms; el 95 % de las recepciones se refleja en el dashboard en menos de 5 s. En **disponibilidad**, Inventario está disponible el 99,5 % del horario operativo y, si cae el broker, no se pierde ningún hecho: el Outbox los publica en menos de 2 minutos al recuperarse. En **seguridad**, el 100 % de los ajustes de stock exige motivo y queda auditado, y nadie aprueba su propia sugerencia por encima de USD 2.000. En **escalabilidad**, el consumidor de telemetría escala de forma independiente cuando hay más de 1.000 mensajes pendientes. En **consistencia**, nunca se reserva más stock del que tiene un lote. En **mantenibilidad**, agregar una política de reposición o un transportista no modifica el flujo principal.

La tabla de consistencia separa las operaciones que requieren transacción local (recepción, reserva, consumo de reserva, ajuste y aprobación de compra) de las que aceptan consistencia eventual (alertas, dashboard, estado de despacho, telemetría y analítica). Detalle: `docs/calidad/requisitos.md` y `docs/calidad/seguridad.md`.

## Patrones y SOLID

Se justificaron seis patrones, cada uno con su problema, ubicación, beneficios, costos y límites:

1. **Puertos y adaptadores** separa el dominio de la infraestructura y deja preparada la separación en microservicios (ADR-001).
2. **Outbox con consumidores idempotentes** garantiza que el cambio de saldo y su notificación no queden separados (ADR-003).
3. **CQRS** alimenta el dashboard con una proyección de lectura que nunca es fuente de verdad (ADR-005).
4. **State** protege las transiciones de Pedido, Reserva y Orden de compra.
5. **Strategy** permite cambiar la política FEFO o la de reposición sin tocar el flujo (ADR-007).
6. **Circuit Breaker con reintento idempotente** evita que una falla de Flota o de un transportista detenga la bodega (ADR-006).

Los principios SOLID se evidencian en un diagrama de clases y en pseudocódigo:
- **S (responsabilidad única):** el cálculo de reposición está separado del registro de movimientos.
- **O (abierto/cerrado):** una nueva política de selección de lotes o de reposición es una clase nueva.
- **L (sustitución de Liskov):** cualquier adaptador de transportista sustituye a otro porque todos cumplen el mismo contrato idempotente.
- **I (segregación de interfaces):** Inventario expone interfaces separadas de consulta, reserva, ajuste y registro.
- **D (inversión de dependencias):** el servicio de reservas depende de puertos, no de clientes concretos.

Cada decisión indica el cambio futuro que facilita. Detalle: `docs/patrones/informe.md`, `docs/patrones/solid.md` y `docs/diagramas/solid-clases.puml`.

## Flujo C — Reserva, FEFO y despacho (para la presentación)

Fulfillment solicita la reserva a Inventario de forma síncrona, porque necesita saber en el momento si hay stock. Inventario aplica FEFO: descarta los lotes vencidos o que vencen antes de la entrega, ordena por vencimiento y desempata por fecha de recepción. Crea la reserva y descuenta el disponible en una sola transacción, de modo que dos pedidos nunca obtienen las mismas unidades. Luego Fulfillment crea la tarea de preparación y, al terminar el picking, solicita el despacho a Flota a través de un Circuit Breaker. Flota asigna AMR o camión y muelle, calcula la ruta y publica el progreso. Fulfillment, dueño del pedido, lo marca como despachado. Detalle: `docs/arquitectura/flujos.md`.

## Analítica

El Lakehouse recibe solo hechos de negocio desde el broker y nunca escribe en los servicios operativos. Calcula, entre otros, la rotación (salidas del periodo / inventario promedio), la tasa de quiebre, las unidades próximas a vencer en 30 días y la puntualidad de despachos. Detalle: `docs/arquitectura/analitica.md`.
