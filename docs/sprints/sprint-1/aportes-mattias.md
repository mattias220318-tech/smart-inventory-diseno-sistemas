# Aportes de Sprint 1 — Mattias Carvajal

| Campo | Valor |
|---|---|
| Historias | HA-04 (apoyo), HA-05 (apoyo) |
| Rol responsable | Mattias Carvajal |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Este archivo agrupa los dos insumos del Sprint 1. La parte 1 se integró en [limites.md](../../arquitectura/limites.md) y la parte 2 en [riesgos.md](../riesgos.md).

---

## 1. Revisión de responsabilidad única y patrones candidatos (para HA-04)

| Capacidad | Responsabilidad única (una frase) | Mezcla que se debe evitar | Patrones candidatos |
|---|---|---|---|
| Catálogo y ubicaciones | Mantener el maestro de productos, SKU y ubicaciones físicas. | Guardar existencias o saldos en Catálogo. | Puertos y adaptadores; Adapter / capa anticorrupción hacia el ERP. |
| Inventario | Ser la verdad de las existencias por ubicación y lote, sus movimientos y sus reservas. | Calcular reposición o cambiar el estado de un pedido. | Outbox + idempotencia; Strategy (selección de lote FEFO); State (Reserva); Puertos y adaptadores. |
| Reposición y compras | Decidir cuándo y cuánto comprar y gestionar la orden de compra. | Modificar saldos: solo reacciona a hechos publicados por Inventario. | Strategy (política de reposición); State (Orden de compra); consumidor idempotente. |
| Pedidos y fulfillment | Gestionar el ciclo de vida del pedido y su preparación. | Elegir lotes (es de Inventario) o rutas y vehículos (es de Flota). | State (Pedido); Circuit Breaker + reintento hacia Flota. |
| Flota y operación | Ejecutar el movimiento físico: AMR, camiones, muelles, rutas y telemetría. | Cambiar el estado del pedido: Flota publica el progreso y Fulfillment lo aplica. | Adapter (transportistas, plataforma AMR); Circuit Breaker; Pub/Sub para telemetría. |
| Dashboard / capa de aplicación | Mostrar información y dirigir cada acción a la capacidad dueña. | Ser dueño de datos o contener reglas de negocio. | CQRS / proyección de lectura; Backend for Frontend (BFF). |
| Analítica | Conservar el histórico y calcular indicadores y predicciones. | Escribir en cualquier servicio operativo. | Pub/Sub (solo consume); Lakehouse. |

### Observaciones para "Responsabilidades disputadas"

1. **Alerta bajo mínimo.** El enunciado permite que la detecte la proyección o Reposición. El contexto común eligió Reposición, que es lo coherente porque el mínimo es dato de Reposición. Hay que dejarlo escrito para que ningún diagrama muestre la alerta saliendo del dashboard.
2. **Estado "Despachado / Entregado" del pedido.** Flota conoce el hecho físico, pero el estado del pedido es de Fulfillment. Flota publica "Despacho completado" y Fulfillment cambia el estado. Así se evita una escritura cruzada.
3. **Reserva.** Fulfillment la solicita, pero la reserva (y la elección FEFO del lote) es de Inventario, porque compite directamente con el saldo (ADR-004).

---

## 2. Riesgos técnicos (para HA-05)

Exposición = probabilidad × impacto.

| ID | Riesgo | Categoría | P (1-5) | I (1-5) | Exposición | Mitigación | Dueño | Estado S1 |
|---|---|---|---|---|---|---|---|---|
| RT-01 | Dos reservas simultáneas asignan el mismo lote y se promete stock que no existe. | Arquitectura | 3 | 5 | 15 | Inventario es el único escritor de reservas (ADR-004); asigna el lote y descuenta el disponible en la misma transacción local. | Mattias | Abierto |
| RT-02 | Cae el broker y se pierden hechos de negocio (recepciones, cambios de saldo). | Arquitectura | 3 | 4 | 12 | Outbox guarda el evento junto con el movimiento y lo reenvía al recuperarse (ADR-003, ADR-008). | Sebastián | Abierto |
| RT-03 | Eventos duplicados o fuera de orden alteran la proyección o generan sugerencias repetidas. | Arquitectura | 4 | 3 | 12 | Consumidores idempotentes: cada hecho tiene identificador único y se ignora si ya se procesó; Reposición no abre una segunda sugerencia para el mismo SKU. | Mattias | Abierto |
| RT-04 | Un transportista externo o Flota inestable bloquea los pedidos. | Arquitectura | 3 | 3 | 9 | Circuit Breaker y reintento idempotente (ADR-006); el pedido queda en "Despacho solicitado" sin perderse. | Mattias | Abierto |
| RT-05 | La telemetría de alta frecuencia satura a los consumidores. | Arquitectura | 3 | 3 | 9 | Gateway de telemetría separado; consumidor que escala por mensajes pendientes; se muestra la última posición conocida. | Ramsés | Abierto |
| RT-06 | Los usuarios deciden con datos atrasados del dashboard sin saberlo. | Arquitectura | 3 | 3 | 9 | Sello "actualizado hace N s" y aviso al superar el umbral de HA-13 (ADR-005). | José | Abierto |

## Lista de verificación

- [x] Cada capacidad tiene una responsabilidad expresada en una frase.
- [x] Cada capacidad declara qué no debe hacer (mezcla a evitar).
- [x] Patrones candidatos propuestos por capacidad.
- [x] Cuatro riesgos técnicos pedidos (broker, duplicados, reservas concurrentes, transportistas) más dos adicionales.
- [x] Integrado en [limites.md](../../arquitectura/limites.md) y [riesgos.md](../riesgos.md).

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Primera versión | HA-04, HA-05 |
| 1.0 | 2026-11-27 | Encabezado común, nombres alineados con el glosario y el C4 nivel 2 | HA-20 |
