# Visión del producto

| Campo | Valor |
|---|---|
| Historia | HA-01 |
| Rol responsable | Briana Palacios (Product Owner) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

## 1. Declaración de visión

> **Para** empresas de distribución que operan bodegas con productos perecibles o con fecha de vencimiento,
> **que necesitan** saber en todo momento cuánto stock tienen, en qué ubicación y de qué lote, y despachar sin perder producto por vencimiento,
> **Smart Inventory es** una plataforma de inventario, fulfillment y operación logística
> **que** controla existencias por lote y ubicación, sugiere reposiciones a tiempo, prepara pedidos con criterio FEFO y coordina AMR, camiones y muelles desde un dashboard en vivo.
> **A diferencia de** las hojas de cálculo y los sistemas de inventario que solo registran cantidades totales,
> **nuestro producto** trata cada lote como unidad de control y conecta la bodega interna con el patio exterior, con una arquitectura que puede crecer hacia microservicios sin rehacerse.

## 2. Problema actual

| # | Dolor | Consecuencia |
|---|---|---|
| D1 | El stock se lleva por SKU, no por lote ni ubicación. | Nadie sabe qué lote despachar; se pierde tiempo buscando en racks. |
| D2 | Vencimientos no detectados a tiempo. | Producto vencido que se descarta o, peor, que se despacha al cliente. |
| D3 | Picking sin criterio FEFO. | Salen primero los lotes nuevos y se vencen los antiguos. |
| D4 | Las compras se deciden tarde, revisando reportes manuales. | Quiebres de stock y pedidos incompletos. |
| D5 | Muelles y patio congestionados, sin visibilidad de camiones. | Camiones esperando, despachos tardíos. |
| D6 | No hay una vista única de la operación. | Cada jefe consulta un sistema distinto; las decisiones se toman con datos atrasados. |

## 3. Interesados

| Interesado | Interés | Influencia | Qué espera del sistema | Módulo que más usa |
|---|---|---|---|---|
| Gerente de operaciones | Costos, nivel de servicio, pérdidas | Alta | Indicadores confiables y alertas | Dashboard, Analítica |
| Jefe / supervisor de bodega | Exactitud del stock, orden en bodega | Alta | Saldos por lote y ubicación, ajustes controlados | Inventario |
| Operador de recepción | Registrar rápido lo que llega | Media | Registro simple de lote, cantidad, ubicación y vencimiento | Inventario |
| Preparador | Saber qué recoger y dónde | Media | Tareas de picking con lote y ubicación exactos | Pedidos y fulfillment |
| Planificador de compras | No quedarse sin stock | Alta | Alertas bajo mínimo y sugerencias calculadas | Reposición y compras |
| Aprobador de compras | Controlar el gasto | Alta | Aprobar con información y límites de monto | Reposición y compras |
| Coordinador de despacho | Pedidos a tiempo | Media | Estado de pedidos, AMR, camiones y muelles | Flota, Fulfillment |
| Analista | Entender tendencias | Media | Histórico de movimientos, rotación, quiebres | Analítica |
| Administrador de TI | Seguridad y operación del sistema | Media | Roles, permisos y componentes que se puedan mantener | Todos |
| Proveedor (externo) | Recibir órdenes claras | Baja | Órdenes de compra correctas y a tiempo | Reposición y compras |
| Transportista (externo) | Saber cuándo y dónde cargar | Baja | Muelle y horario asignados | Flota |

## 4. Métricas de éxito del producto

| Métrica | Línea base | Meta a 6 meses |
|---|---|---|
| Quiebres de stock mensuales | Medición en el primer mes | −30 % |
| Lotes despachados vencidos | Medición en el primer mes | 0 |
| Unidades descartadas por vencimiento | Medición en el primer mes | −40 % |
| Pedidos despachados a tiempo | Medición en el primer mes | ≥ 95 % |

## 5. Preguntas para validar con operaciones

Preguntas para una entrevista con el jefe de logística u operaciones, antes de cerrar reglas de negocio:

1. ¿Qué productos tienen fecha de vencimiento y cuáles no?
2. ¿Con cuántos días de anticipación un lote "por vencer" deja de poder despacharse?
3. ¿Quién aprueba hoy las compras y hasta qué monto?
4. ¿Cómo se define hoy el mínimo de cada producto y cada cuánto se revisa?
5. ¿Cuánto tarda cada proveedor en entregar (lead time)?
6. ¿Qué pasa hoy cuando no alcanza el stock para un pedido: se despacha parcial o se espera?
7. ¿Cuántos muelles hay y cómo se asignan a los camiones?
8. ¿Qué tareas hacen los AMR y cuáles se hacen a mano?
9. ¿Qué ajustes de inventario son frecuentes y por qué motivos?
10. ¿Qué indicadores revisa el gerente cada día?

Las respuestas actualizan las reglas marcadas como [SUPUESTO] en el backlog y en los flujos.

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-27 | Primera versión | HA-01 |
| 1.0 | 2026-11-27 | Versión de entrega | HA-20 |
