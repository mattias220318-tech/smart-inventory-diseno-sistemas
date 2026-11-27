# Dashboard — propuesta funcional y visual

| Campo | Valor |
|---|---|
| Historias | HU-12, HU-13 |
| Rol responsable | José Rosero (criterios refinados con Briana Palacios, HA-17) |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

El dashboard es una **vista de consulta** alimentada por la proyección de lectura (ADR-005). **No es dueño de ningún dato ni ejecuta acciones por sí mismo**: cada botón envía la acción, a través de la capa de aplicación, a la capacidad dueña.

## 1. Indicadores

| Indicador | Definición | Fuente (hecho de qué capacidad) | Frecuencia de actualización |
|---|---|---|---|
| Stock disponible vs reservado | Σ disponible y Σ reservado de todos los lotes | "Saldo cambiado", "Stock reservado" (Inventario) | Por evento; 95 % en < 5 s |
| SKU bajo mínimo | Cantidad de SKU con alerta abierta | "Alerta bajo mínimo" / "Alerta cerrada" (Reposición) | Por evento |
| Lotes por vencer en 30 días | Lotes con vencimiento entre hoy y hoy + 30 días | Vencimiento del lote (Inventario) | Recalculo diario + por evento |
| Pedidos por estado | Cantidad de pedidos en cada estado del flujo | Hechos del pedido (Fulfillment) | Por evento |
| Órdenes de compra por aprobar | Sugerencias pendientes de aprobación | "Sugerencia creada" (Reposición) | Por evento |
| Ocupación de muelles | Muelles ocupados / total | "Despacho asignado", citas de patio (Flota) | Por evento |
| AMR activos | AMR con señal y tarea / total | "Posición agregada" (Flota) | Cada 2 s (agregado) |
| Despachos a tiempo (hoy) | Despachos completados a tiempo / completados | "Despacho completado" (Flota) | Por evento |

## 2. Alertas

| Alerta | Severidad | Regla que la dispara | Acción disponible | Capacidad que ejecuta la acción |
|---|---|---|---|---|
| SKU bajo mínimo | Media | Disponible + en tránsito < mínimo (R-B1) | Ver y aprobar sugerencia | Reposición y compras |
| Lote por vencer | Alta si < 7 días; media si < 30 | Vencimiento dentro del umbral | Ver lote; priorizar salida | Inventario |
| Reserva parcial o rechazada | Media | Reserva confirmada parcial o rechazada | Ver pedido; aceptar despacho parcial | Fulfillment |
| AMR sin señal | Media | > 30 s sin telemetría | Ver última posición | Flota |
| Camión en espera prolongada | Alta si > 30 min | Tiempo en zona de espera | Asignar muelle | Flota |
| Transportista sin respuesta | Media | Circuit Breaker abierto | Ver pedidos afectados | Fulfillment / Flota |
| Datos atrasados | Informativa | Proyección con más de 15 s sin actualizar | — | — |

## 3. Tiempo máximo de actualización y aviso de consistencia eventual

| Vista | Tiempo máximo (95 %) | Aviso |
|---|---|---|
| Indicadores e inventario | 5 s (QS-REN-03) | Sello "Datos actualizados hace N s" siempre visible |
| Alertas y sugerencias | 60 s desde el cambio de saldo (QS-REN-04) | Igual |
| Planta interna (AMR) | 5 s (HU-11) | AMR en gris "sin señal" con hora de la última posición |
| Planta externa | 5 s | Sello de antigüedad |

Si un dato supera **15 s** sin actualizarse, el sello cambia a color de advertencia ("Datos con 18 s de antigüedad", ver maqueta externa) (QS-CON-03).

## 4. Navegación

Alerta "SKU bajo mínimo" → detalle de la sugerencia de reposición (cantidad, fórmula, proveedor, historial de saldo) → botón **Aprobar / Rechazar**, visible solo para roles con permiso (HU-15). Al aprobar, la capa de aplicación envía la decisión a Reposición, que valida con el disponible autorizado de Inventario (Flujo B, paso 8).

## 5. Propuesta visual

Las imágenes usan **datos ilustrativos** y no representan una conexión con servicios reales. Ambas vistas comparten la barra superior con el sello de antigüedad, las pestañas por módulo (inventario, reposición, pedidos, lotes, plantas, analítica), los indicadores principales y la barra de alertas.

### Planta interna

![Planta interna](planta-interna.png)

- **Quién la usa:** supervisor de bodega, preparadores y coordinador.
- **Qué decisiones permite:** qué lote sacar primero (color por cercanía al vencimiento), dónde hay espacio para ubicar recepciones, qué AMR está libre o sin señal.
- **Qué la alimenta:** proyección con saldos por ubicación y lote (Inventario) y posiciones de AMR (Flota).

### Planta externa

![Planta externa](planta-externa.png)

- **Quién la usa:** coordinador de despacho y jefe de patio.
- **Qué decisiones permite:** a qué muelle enviar cada camión, qué camiones llevan demasiado tiempo esperando, qué despachos están en riesgo de atraso.
- **Qué la alimenta:** proyección con muelles, citas de patio y telemetría de camiones (Flota) y estados del pedido (Fulfillment).

Fuentes editables: [planta-interna.svg](planta-interna.svg) · [planta-externa.svg](planta-externa.svg).

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 1.0 | 2026-11-27 | Indicadores, alertas, tiempos, navegación y maquetas | HU-12, HU-13 |
