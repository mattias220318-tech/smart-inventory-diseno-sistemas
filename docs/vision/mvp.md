# MVP y épicas

| Campo | Valor |
|---|---|
| Historia | HA-02 |
| Rol responsable | Briana Palacios (Product Owner) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

## 1. Alcance del MVP

El MVP cubre el recorrido **recepción → actualización de stock → alerta → reposición**, más la **reserva con FEFO** y una asignación básica de despacho. Es el recorrido que se presenta como flujo vertical y el que resuelve los dolores D1 a D4 de la visión.

Coincide con los límites de servicio de [limites.md](../arquitectura/limites.md): en el MVP todas las capacidades conviven en un monolito modular (ADR-001); Flota, la proyección de lectura y Analítica son candidatas a separarse primero.

## 2. Dentro y fuera del MVP

| Funcionalidad | ¿En el MVP? | Razón |
|---|---|---|
| Catálogo de productos, SKU y ubicaciones | Sí | Sin catálogo no se puede registrar nada. |
| Recepción por lote con vencimiento | Sí | Es el origen de los datos de stock (Flujo A). |
| Consulta de existencias por ubicación y lote | Sí | Dolor D1. |
| Transferencias y ajustes con motivo | Sí | Exactitud del stock y control de pérdidas. |
| Alerta bajo mínimo y sugerencia de reposición | Sí | Dolor D4 (Flujo B). |
| Aprobación y orden de compra | Sí | Cierra el recorrido de reposición. |
| Reserva con FEFO y tarea de preparación | Sí | Dolores D2 y D3 (Flujo C). |
| Asignación básica de AMR, camión y muelle | Sí, básica | Permite cerrar el pedido; sin optimización de rutas. |
| Dashboard de indicadores, alertas y flujo de pedidos | Sí | Vista única de la operación (D6). |
| Planta interna (racks, lotes, AMR) | Sí, simplificada | Ubica físicamente lotes y AMR. |
| Planta externa completa (patio, citas, tiempos de espera) | No | Requiere integración con transportistas; segunda versión. |
| Analítica predictiva (demanda proyectada) | No | Necesita histórico de varios meses. |
| Analítica histórica básica (rotación, quiebres, vencimientos) | Sí, básica | Mide las métricas de éxito. |
| Integración con ERP | No | Se deja la capa anticorrupción diseñada, sin construir. |
| Roles y permisos | Sí | Las operaciones sensibles lo requieren desde el inicio. |

## 3. Épicas

| ID | Nombre | Objetivo de negocio | Historias | ¿MVP? |
|---|---|---|---|---|
| E1 | Catálogo y ubicaciones | Tener un maestro único de productos y ubicaciones | HU-01 | Sí |
| E2 | Inventario por lote | Saber cuánto hay, dónde y de qué lote | HU-02, HU-03, HU-04 | Sí |
| E3 | Reposición y compras | Comprar a tiempo y con control | HU-05, HU-06, HU-07 | Sí |
| E4 | Pedidos y fulfillment | Preparar pedidos con FEFO | HU-08, HU-09 | Sí |
| E5 | Flota y operación | Despachar con AMR, camiones y muelles | HU-10, HU-11 | Parcial (asignación básica) |
| E6 | Dashboard | Ver la operación en una sola pantalla | HU-12, HU-13 | Sí (planta externa fuera) |
| E7 | Analítica y seguridad | Medir resultados y proteger operaciones | HU-14, HU-15 | Parcial (sin predicción) |

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-27 | Primera versión | HA-02 |
| 1.0 | 2026-11-27 | Versión de entrega, alineada con límites | HA-20 |
