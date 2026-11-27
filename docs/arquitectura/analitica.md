# Analítica

| Campo | Valor |
|---|---|
| Historia | HU-14 |
| Rol responsable | Mattias Carvajal |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |
| Relacionado | ADR-005, HA-09, HA-13 |

Analítica conserva el histórico y calcula indicadores y predicciones sobre un **Lakehouse alimentado por el broker**. **Nunca escribe en los servicios operativos**: solo consume hechos de negocio y ofrece resultados de lectura.

## 1. Ubicación en el C4

- **Contenedor:** Lakehouse (C4 nivel 2), consumidor del broker de eventos, igual que la proyección de lectura pero con otro propósito: la proyección sirve a la operación en segundos; el Lakehouse sirve al análisis en minutos u horas.
- **Entrada:** solo hechos publicados en el broker. No hay conexión a las bases de Inventario, Reposición, Fulfillment ni Flota; así los analistas no cargan ni modifican las bases operativas.
- **Organización conceptual en tres zonas:** crudo (hechos tal como llegan), depurado (sin duplicados, con identificadores unificados) e indicadores (listos para consultar).
- **Salida:** indicadores para el dashboard y el analista; la demanda proyectada puede ser **leída** por Reposición para su sugerencia (Reposición sigue siendo dueña de la sugerencia).
- **Datos no relacionales:** el Lakehouse puede guardar también fotos de recepción o comentarios de clientes, algo que un data warehouse relacional no admite bien.

## 2. Hechos de negocio que recibe

| Hecho | Capacidad que lo publica | Para qué indicadores |
|---|---|---|
| Recepción registrada | Inventario | Inventario promedio, cumplimiento de proveedor |
| Saldo cambiado | Inventario | Inventario promedio, quiebres |
| Salida registrada | Inventario | Rotación, demanda |
| Ajuste registrado (con motivo) | Inventario | Mermas, exactitud de inventario |
| Stock reservado / Reserva rechazada | Inventario | Tasa de quiebre |
| Lote vencido / próximo a vencer | Inventario | Unidades por vencer, mermas por vencimiento |
| Alerta bajo mínimo, sugerencia creada y aprobada | Reposición | Tiempo de respuesta de compras |
| Orden de compra emitida y recibida | Reposición | Cumplimiento de proveedor |
| Pedido creado, preparado y despachado | Fulfillment | Tiempo de ciclo del pedido |
| Despacho asignado y completado | Flota | Puntualidad de despachos, uso de muelles |
| Telemetría agregada (por minuto) | Flota | Uso de AMR |

## 3. Indicadores

| Indicador | Fórmula | Frecuencia | Uso |
|---|---|---|---|
| Rotación de inventario | Unidades de salida del periodo / inventario promedio del periodo | Diaria (acumulado mensual) | Detectar SKU lentos o sobrestock |
| Días de inventario | Días del periodo / rotación | Diaria | Planificar compras |
| Tasa de quiebre | Líneas de pedido sin reserva completa por falta de stock / total de líneas de pedido del periodo × 100 | Cada hora | Medir el éxito de la reposición (meta del PO: −30 %) |
| Unidades próximas a vencer | Σ unidades de lotes con vencimiento entre hoy y hoy + 30 días | Diaria | Priorizar salidas y promociones |
| Mermas por vencimiento | Unidades ajustadas con motivo "vencimiento" / unidades recibidas del periodo × 100 | Semanal | Evaluar FEFO |
| Puntualidad de despachos | Despachos completados a tiempo / total de despachos completados × 100 | Cada hora | Desempeño de Flota y transportistas |
| Tiempo de ciclo del pedido | Mediana de (hora de despacho − hora de creación) | Cada hora | Eficiencia de preparación |
| Cumplimiento de proveedor | Órdenes recibidas completas y a tiempo / órdenes recibidas × 100 | Semanal | Elegir proveedores y lead time |
| Uso de AMR | Minutos de AMR en tarea / minutos disponibles × 100 | Diaria | Dimensionar la flota |
| Demanda proyectada (predicción) | Promedio móvil ponderado de salidas de las últimas 8 semanas por SKU, ajustado por temporada [SUPUESTO: modelo inicial simple] | Semanal | Insumo de lectura para Reposición; fuera del MVP |

## 4. Reglas

- Analítica no tiene permisos de escritura sobre ningún servicio operativo (ADR-002, HU-15).
- Los hechos repetidos se descartan en la zona depurada (mismo identificador de hecho), igual que en los otros consumidores.
- Un indicador analítico nunca dispara una acción por sí mismo: si sugiere comprar, la decisión es de Reposición.

## Lista de verificación

- [x] Hechos recibidos y capacidad que los publica.
- [x] Indicadores con fórmula y frecuencia (incluye los 4 pedidos).
- [x] Ubicación en el C4.
- [x] Aclaración de que Analítica nunca escribe en los servicios operativos.
- [x] Indicadores del dashboard alineados con [dashboard.md](../dashboard/dashboard.md).

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Primera versión | HU-14 |
| 1.0 | 2026-11-27 | Encabezado común, nombres alineados con el glosario y el C4 nivel 2 | HA-20 |
