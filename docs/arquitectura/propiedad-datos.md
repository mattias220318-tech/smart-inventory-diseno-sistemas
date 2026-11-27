# Propiedad de datos

| Campo | Valor |
|---|---|
| Historia | HA-09 |
| Rol responsable | José Rosero, validado contra el C4 por Sebastián Granja |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

**Cada dato tiene exactamente un escritor.** Los demás lo leen por consulta inmediata (síncrona) o se enteran por un hecho de negocio (asíncrono). La proyección del dashboard y el Lakehouse son copias de lectura.

## 1. Matriz

| Dato | Dueño (único escritor) | Quién lo lee | Cómo se entera el lector | Consistencia | Historias |
|---|---|---|---|---|---|
| SKU | Catálogo | Inventario, Reposición, Fulfillment, proyección | Consulta inmediata (validar) / hecho "SKU registrado" | Inmediata para validar; eventual para copias | HU-01, HU-02 |
| Categoría | Catálogo | Inventario (controla vencimiento), Inventario y Reposición (política) | Consulta inmediata | Inmediata | HU-01 |
| Bodega | Catálogo | Inventario, proyección | Consulta inmediata / hecho | Eventual para la proyección | HU-01 |
| Zona | Catálogo | Inventario, proyección | Consulta inmediata / hecho | Eventual para la proyección | HU-01, HU-13 |
| Ubicación | Catálogo | Inventario, Fulfillment, proyección | Consulta inmediata | Inmediata | HU-01, HU-02 |
| Saldo (disponible y reservado) | Inventario | Reposición, Fulfillment, proyección, Lakehouse | Hecho "Saldo cambiado"; consulta al aprobar o reservar | Eventual para alertas; inmediata al aprobar o reservar | HU-02, HU-03, HU-05 |
| Lote | Inventario | Fulfillment (tarea), proyección, Lakehouse | Respuesta de la reserva / hecho | Inmediata en la reserva | HU-02, HU-08 |
| Vencimiento del lote | Inventario | Proyección, Lakehouse | Hecho | Eventual | HU-02, HU-13, HU-14 |
| Movimiento | Inventario | Lakehouse, proyección (historial) | Hecho "Recepción registrada" / "Salida registrada" | Eventual | HU-02, HU-03, HU-04 |
| Reserva | Inventario | Fulfillment | Respuesta inmediata | Inmediata | HU-08, HU-09 |
| Mínimo y stock de seguridad | Reposición | Proyección | Hecho | Eventual | HU-05 |
| Alerta bajo mínimo | Reposición | Proyección | Hecho "Alerta bajo mínimo" | Eventual | HU-05, HU-12 |
| Sugerencia de reposición | Reposición | Proyección | Hecho "Sugerencia creada" | Eventual | HU-06 |
| Proveedor | Reposición | Proyección | Hecho | Eventual | HU-06 |
| Orden de compra | Reposición | Proyección, Lakehouse, Inventario (referencia al recibir) | Hecho "Orden de compra creada" | Eventual | HU-07 |
| Pedido | Fulfillment | Proyección, Lakehouse | Hecho "Pedido reservado / despachado" | Eventual | HU-08, HU-12 |
| Tarea de preparación | Fulfillment | Proyección | Hecho | Eventual | HU-09 |
| AMR | Flota | Proyección | Hecho "Posición agregada" | Eventual | HU-10, HU-11 |
| Ruta | Flota | Proyección | Hecho "Despacho asignado" | Eventual | HU-10 |
| Telemetría | Flota | Proyección, Lakehouse (agregada) | Hecho | Eventual | HU-11 |
| Camión | Flota | Proyección | Hecho | Eventual | HU-10, HU-13 |
| Muelle | Flota | Proyección | Hecho | Eventual | HU-10, HU-13 |
| Cita de patio | Flota | Proyección | Hecho | Eventual | HU-13 |
| Indicador del dashboard | Proyección de lectura (copia calculada) | Capa de aplicación | Consulta de lectura | Eventual | HU-12 |
| Histórico analítico | Lakehouse (copia) | Analista, Reposición (demanda proyectada, solo lectura) | Consulta de lectura | Eventual | HU-14 |

## 2. Copias de lectura

| Copia | Qué replica | Por qué nunca es fuente |
|---|---|---|
| Proyección de lectura | Saldos, alertas, sugerencias, órdenes, pedidos, posiciones de AMR y estado de muelles | Se arma con hechos que llegan con retraso; las acciones se validan siempre contra el dueño (ADR-005) |
| Lakehouse | Todos los hechos de negocio y la telemetría agregada | Sirve para análisis histórico; no tiene permisos de escritura en servicios operativos |

## 3. Entidades por capacidad

![Entidades por capacidad](../diagramas/entidades-por-capacidad.svg)

Las relaciones entre capacidades son **por identificador** (líneas punteadas), no por clave foránea compartida: por ejemplo, la tarea de preparación guarda el identificador de la reserva, pero la reserva vive solo en Inventario.

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 1.0 | 2026-11-27 | 25 datos con su único escritor; copias de lectura; diagrama de entidades | HA-09 |
