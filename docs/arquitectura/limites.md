# Mapa de capacidades y límites de servicio

| Campo | Valor |
|---|---|
| Historia | HA-04 |
| Rol responsable | Sebastián Granja (Líder de arquitectura), con aportes de Mattias Carvajal |
| Elaborado por | Mattias Carvajal, con asistencia de IA |
| Revisión | Revisión integral HA-20 |
| Versión | 1.0 |
| Fecha | 2026-11-27 |

Smart Inventory se divide en **7 capacidades de negocio**. Cada una tiene un dueño claro, posee sus datos y se comunica con las demás solo por interacciones explícitas (consultas o comandos síncronos, o hechos de negocio asíncronos). No se califica cuántos servicios hay, sino que cada límite esté justificado.

## 1. Capacidades

### Catálogo y ubicaciones
- **Propósito:** maestro único de productos y del espacio físico.
- **Responsabilidades:** registrar SKU, categorías, bodegas, zonas y ubicaciones; definir si una categoría controla vencimiento.
- **Datos que posee:** SKU, categoría, bodega, zona, ubicación (con capacidad).
- **Datos que lee:** ninguno de otras capacidades.
- **Produce:** "SKU registrado", "Ubicación registrada". **Consume:** maestros del ERP (vía capa anticorrupción).
- **Lenguaje:** SKU, categoría, bodega, zona, ubicación, capacidad.

### Inventario
- **Propósito:** ser la verdad del stock por ubicación y lote.
- **Responsabilidades:** registrar recepciones, salidas, transferencias y ajustes; mantener saldos e historial; reservar stock con FEFO; consumir y liberar reservas.
- **Datos que posee:** saldo, lote, vencimiento, movimiento, reserva, Outbox.
- **Datos que lee:** SKU y ubicación (de Catálogo, por consulta).
- **Produce:** "Recepción registrada", "Saldo cambiado", "Stock reservado", "Reserva rechazada", "Salida registrada", "Reserva liberada", "Ajuste registrado". **Consume:** —.
- **Lenguaje:** lote, saldo, disponible, reservado, movimiento, recepción, ajuste, FEFO.

### Reposición y compras
- **Propósito:** comprar a tiempo y con control.
- **Responsabilidades:** mantener mínimos y stock de seguridad; detectar SKU bajo mínimo; calcular sugerencias; gestionar aprobación y órdenes de compra; administrar proveedores.
- **Datos que posee:** mínimo, stock de seguridad, alerta, sugerencia, proveedor, orden de compra.
- **Datos que lee:** disponible autorizado (de Inventario, al aprobar); hechos de Inventario.
- **Produce:** "Alerta bajo mínimo", "Sugerencia de reposición creada", "Orden de compra creada". **Consume:** "Saldo cambiado", "Recepción registrada".
- **Lenguaje:** mínimo, alerta, sugerencia, proveedor, tiempo de entrega, orden de compra, aprobación.

### Pedidos y fulfillment
- **Propósito:** llevar cada pedido desde su creación hasta el despacho.
- **Responsabilidades:** gestionar pedidos y sus estados; solicitar reservas; crear tareas de preparación; solicitar despacho.
- **Datos que posee:** pedido, línea de pedido, tarea de preparación.
- **Datos que lee:** confirmación de reserva (de Inventario); progreso de despacho (de Flota, por hechos).
- **Produce:** "Pedido reservado", "Pedido preparado", "Pedido despachado". **Consume:** "Despacho completado".
- **Lenguaje:** pedido, línea, preparación, picking, despacho solicitado.

### Flota y operación
- **Propósito:** ejecutar el movimiento físico.
- **Responsabilidades:** asignar AMR o camión y muelle; calcular rutas; recibir telemetría; administrar patio y citas.
- **Datos que posee:** AMR, ruta, telemetría, camión, muelle, cita de patio.
- **Datos que lee:** solicitud de despacho (de Fulfillment).
- **Produce:** "Despacho asignado", "Progreso de despacho", "Despacho completado", "Posición agregada". **Consume:** telemetría del Gateway.
- **Lenguaje:** AMR, ruta, muelle, patio, telemetría, recogida.

### Dashboard / capa de aplicación
- **Propósito:** mostrar la operación y dirigir cada acción a su dueño.
- **Responsabilidades:** componer vistas a partir de la proyección; enviar acciones (aprobar, reservar, registrar) a la capacidad dueña.
- **Datos que posee:** ninguno de negocio. La proyección de lectura es una copia.
- **Consume:** todos los hechos (a través de la proyección).
- **Lenguaje:** indicador, alerta, vista, antigüedad del dato.

### Analítica
- **Propósito:** histórico, indicadores y predicciones.
- **Datos que posee:** histórico analítico (copia de hechos).
- **Consume:** todos los hechos del broker. **Nunca escribe** en servicios operativos.
- **Lenguaje:** rotación, quiebre, puntualidad, demanda proyectada.

## 2. Justificación de cada límite

| Capacidad | Cohesión del lenguaje | Propiedad exclusiva de datos | Ritmo de cambio | Escala o falla independiente |
|---|---|---|---|---|
| Catálogo | Vocabulario de maestros, distinto del operativo | SKU y ubicaciones | Bajo | No lo necesita |
| Inventario | Lote, saldo y reserva van siempre juntos | Saldo, lote, movimiento, reserva | Medio | Sí: la reserva es crítica y síncrona |
| Reposición | Habla de compras, no de movimientos | Mínimo, sugerencia, orden | Alto (políticas de compra) | Puede fallar sin detener la bodega |
| Fulfillment | Ciclo de vida del pedido | Pedido, tarea | Medio | Escala en temporada alta |
| Flota | Vocabulario físico (rutas, muelles) | AMR, ruta, telemetría | Alto (proveedores de transporte) | Sí: telemetría de alta frecuencia |
| Dashboard | Vocabulario de visualización | Ninguno (copia) | Alto (cambios de UI) | Sí: lectura escalable |
| Analítica | Vocabulario estadístico | Copia histórica | Medio | Sí: cálculos pesados fuera de la operación |

## 3. Agrupación para el MVP (ADR-001)

| Despliegue | Capacidades | Señal que justificaría separar |
|---|---|---|
| Monolito modular (un despliegue, módulos aislados) | Catálogo, Inventario, Reposición, Fulfillment, capa de aplicación | Inventario: más de 600 pedidos/h sostenidos. Reposición: equipo propio o políticas que cambian cada semana. |
| Servicio separado desde el inicio | Flota + Gateway de telemetría | Ya se cumple: 20 mensajes/s de telemetría y dependencia de proveedores externos inestables |
| Consumidores separados | Proyección de lectura, Lakehouse | Ya se cumple: deben escalar con los lectores sin cargar las bases operativas |

Dentro del monolito, cada módulo tiene su propio esquema de base y permisos (ADR-002) y se comunica con los demás por sus puertos, no por tablas compartidas. Así, separar un módulo más adelante no cambia sus límites.

## 4. Mapa de contextos

![Mapa de contextos](../diagramas/mapa-contextos.svg)

| Relación | Tipo | Por qué |
|---|---|---|
| ERP → Catálogo | Capa anticorrupción | El modelo del ERP no debe filtrarse al dominio |
| Catálogo → Inventario | Proveedor → cliente | Inventario depende de que el SKU y la ubicación existan |
| Inventario → Reposición | Publicador → suscriptor | Reposición reacciona a cambios de saldo sin acoplarse |
| Inventario → Fulfillment | Proveedor → cliente | Fulfillment necesita la reserva confirmada al instante |
| Fulfillment → Flota | Cliente → proveedor | Fulfillment solicita despacho; Flota decide cómo |
| Flota → Transportistas / AMR | Capa anticorrupción (Adapter) | Cada proveedor tiene su propio formato |
| Todas → Proyección y Analítica | Conformista | Consumen los hechos tal como se publican |

## 5. Responsabilidades disputadas

| Responsabilidad | Dueño | Razón |
|---|---|---|
| Reserva de stock y selección FEFO | Inventario | La reserva compite directamente con el saldo; solo el dueño del saldo puede garantizar que no se asigne dos veces (ADR-004) |
| Estado del pedido (incluido Despachado) | Fulfillment | Flota conoce el hecho físico, pero lo publica; Fulfillment cambia el estado. Evita escrituras cruzadas |
| Alerta bajo mínimo | Reposición | El mínimo es dato de Reposición; la proyección solo muestra la alerta |
| Indicadores del dashboard | Proyección de lectura | Son copias calculadas desde hechos; no son fuente de verdad (ADR-005) |
| Recepción de una orden de compra | Inventario registra la recepción; Reposición cambia el estado de la orden | Cada uno escribe solo su dato |

## Historial

| Versión | Fecha | Cambio | Historia |
|---|---|---|---|
| 0.1 | 2026-11-24 | Revisión de responsabilidad única y patrones candidatos | HA-04 |
| 1.0 | 2026-11-27 | Mapa completo, agrupación MVP, mapa de contextos y responsabilidades disputadas | HA-04, HA-20 |
